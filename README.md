# Swagger MCP 服务器

[![smithery badge](https://smithery.ai/badge/@tuskermanshu/swagger-mcp-server)](https://smithery.ai/server/@tuskermanshu/swagger-mcp-server)

一个基于Model Context Protocol (MCP)的服务器,用于解析Swagger/OpenAPI文档并生成TypeScript类型和API客户端代码。

<a href="https://glama.ai/mcp/servers/@tuskermanshu/swagger-mcp-server">
  <img width="380" height="200" src="https://glama.ai/mcp/servers/@tuskermanshu/swagger-mcp-server/badge" alt="Swagger Server MCP server" />
</a>

## 功能特点

- 解析Swagger/OpenAPI文档,支持v2和v3规范
- 生成TypeScript类型定义
- 生成不同框架的API客户端代码(Axios、Fetch、React Query等)
- 通过MCP协议提供这些功能,便于与大型语言模型集成
- **优化的大型文档处理**:
  - 内存和文件系统缓存机制
  - 懒加载解析策略
  - 增量解析与部分结果返回
  - 进度反馈
  - 自动识别不同格式的Swagger UI URLs

## 快速开始

### 安装依赖

```bash
npm install
# 或者使用pnpm
pnpm install
```

### 启动服务器

```bash
node start-server.js
```

服务器默认使用标准输入/输出通信。

### 使用MCP工具

可以通过标准输入/输出与MCP服务器通信。以下是一些示例:

```bash
# 解析Swagger文档
node examples/optimized-swagger-parser-example.js

# 生成TypeScript类型
node examples/typescript-generator-example.js

# 生成API客户端
node examples/api-client-generator-example.js
```

## 可用工具

### 1. Swagger/OpenAPI解析工具

#### 标准解析工具 (parse-swagger)

```json
{
  "method": "parse-swagger",
  "params": {
    "url": "https://petstore3.swagger.io/api/v3/openapi.json",
    "includeSchemas": true,
    "includeDetails": true
  }
}
```

#### 优化解析工具 (parse-swagger-optimized)

适用于完整解析,带有高级选项:

```json
{
  "method": "parse-swagger-optimized",
  "params": {
    "url": "https://petstore3.swagger.io/api/v3/openapi.json",
    "includeSchemas": true,
    "includeDetails": true,
    "useCache": true,
    "skipValidation": true,
    "cacheTTLMinutes": 60,
    "lazy