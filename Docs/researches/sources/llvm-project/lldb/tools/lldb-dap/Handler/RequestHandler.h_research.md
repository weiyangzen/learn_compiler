# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/RequestHandler.h

## Purpose
Declares the request-handler framework and concrete DAP request handler classes.

## Important APIs/data structures
Defines `BaseRequestHandler`, `parseArgs`, templated `RequestHandler<Args, Resp>`, `DelayedResponseRequestHandler<Args, Resp>`, and concrete handler classes for launch/attach/control/breakpoint/memory/stack/module requests.

## Control flow
The template parses request arguments, calls derived `Run`, sends success or error responses, then invokes optional `PostRun`. Delayed handlers store a callback in `dap.on_configuration_done` and emit `initialized` before the final response.

## Dependencies
Depends on `DAP`, `DAPError`, `JSONUtils`, protocol base/request/type declarations, LLVM containers/errors/JSON, and optional/type traits.

## Integration points
`DAP::RegisterRequests` instantiates these handlers. Handler feature sets feed adapter capabilities.

## Risks
Template behavior means all derived handlers inherit the same response semantics; mistakes in argument optionality or response type selection can cause incorrect protocol behavior.

## Test/build signals
Compilation validates all handler signatures. Protocol tests should verify capabilities and that each command parses arguments and sends exactly one response.
