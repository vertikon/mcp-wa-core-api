# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-wa-core-api.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-wa-core-api.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-wa-core-api.state.mcp.create` - Criação de novo MCP
- `mcp-wa-core-api.state.mcp.update` - Atualização de MCP existente
- `mcp-wa-core-api.state.mcp.delete` - Exclusão de MCP
- `mcp-wa-core-api.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-wa-core-api.state.events.>` - Todos os eventos de estado
- `mcp-wa-core-api.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-wa-core-api.state.events.template` - Eventos relacionados a templates
- `mcp-wa-core-api.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-wa-core-api.state.cache.invalidate` - Invalidação de cache
- `mcp-wa-core-api.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-wa-core-api.mcp.generate` - Geração de projeto MCP
- `mcp-wa-core-api.mcp.validate` - Validação de projeto MCP
- `mcp-wa-core-api.mcp.deploy` - Deploy de projeto MCP
- `mcp-wa-core-api.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-wa-core-api.mcp.handlers.>` - Todos os handlers MCP
- `mcp-wa-core-api.mcp.handlers.tools` - Handlers de tools
- `mcp-wa-core-api.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-wa-core-api.ai.chat` - Requisições de chat
- `mcp-wa-core-api.ai.rag` - Operações de RAG
- `mcp-wa-core-api.ai.memory` - Operações de memória
- `mcp-wa-core-api.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-wa-core-api.ai.models.>` - Operações com modelos
- `mcp-wa-core-api.ai.models.load` - Carregamento de modelo
- `mcp-wa-core-api.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-wa-core-api.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-wa-core-api.infrastructure.storage.>` - Operações de storage
- `mcp-wa-core-api.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-wa-core-api.services.orchestration.>` - Operações de orquestração
- `mcp-wa-core-api.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-wa-core-api.monitoring.metrics.>` - Publicação de métricas
- `mcp-wa-core-api.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-wa-core-api.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-wa-core-api.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-wa-core-api.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-wa-core-api.<componente>.<evento>` ou `mcp-wa-core-api.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-wa-core-api-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-wa-core-api.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-wa-core-api.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-wa-core-api.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-wa-core-api.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

