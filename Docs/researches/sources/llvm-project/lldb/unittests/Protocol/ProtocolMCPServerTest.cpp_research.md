# Research: sources/llvm-project/lldb/unittests/Protocol/ProtocolMCPServerTest.cpp

## Purpose
This unit test validates LLDB's MCP server request dispatch, capability reporting, tool calls, resource listing, error conversion, and initialized notification logging.

## Important APIs/Data Structures
The test defines `TestTool`, `ErrorTool`, `FailTool`, `TestResourceProvider`, and `TestServer`. The fixture uses `TestTransport<ProtocolDescriptor>`, `MCPBinderUP`, `MockMessageHandler`, `MainLoop`, and `SubsystemRAII<FileSystem, HostInfo, Socket>`. MCP types include `InitializeParams`, `InitializeResult`, `ToolDefinition`, `CallToolParams`, `CallToolResult`, `ListToolsResult`, `Resource`, `ReadResourceResult`, `Response`, and `Error`.

## Control Flow
Setup creates paired transports, binds the server to one side, registers handlers, and records log messages. `Call` sends a request and captures the response after one `MainLoop` iteration. Tests verify `initialize`, `tools/list`, `resources/list`, successful `tools/call`, tool-returned LLVM errors, tool-level `isError` failures, and `notifications/initialized` logging.

## Dependencies
Dependencies include MCP protocol/server/resource/tool/transport headers, LLDB JSON transport testing utilities, host filesystem/socket subsystems, LLVM JSON, LLVM errors, futures/promises, GoogleTest, and GoogleMock.

## Integration Points
The file exercises the MCP server binder over LLDB's JSON transport abstraction, matching the server path used by MCP clients without requiring an external process.

## Risks
The file is disabled on Windows because it is marked flaky there. It uses a controlled in-memory transport, so real pipe/socket framing and client concurrency are outside this test's scope.

## Test/Build Signals
Passing non-Windows tests signal that MCP server registration, dispatch, response serialization, and basic error semantics are working.
