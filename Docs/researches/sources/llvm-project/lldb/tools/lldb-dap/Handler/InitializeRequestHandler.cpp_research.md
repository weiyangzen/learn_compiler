# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/InitializeRequestHandler.cpp

## Purpose
Handles DAP `initialize` by recording client capabilities and returning adapter capabilities.

## Important APIs/data structures
Uses `InitializeRequestArguments`, `InitializeResponse`, `clientFeatures`, `sourceInitFile`, and `DAP::GetCapabilities`.

## Control flow
Stores the client's supported feature set and requested `.lldbinit` sourcing behavior, then returns the adapter's capabilities.

## Dependencies
Depends on command plugin declarations, `DAP`, event/JSON/LLDB utilities, protocol requests, request framework, and LLDB target declarations.

## Integration points
Client features gate later invalidated, memory, run-in-terminal, and reverse-request behavior. Capabilities determine which handlers clients may use.

## Risks
Incorrect capability negotiation can expose unsupported requests or suppress supported features. `sourceInitFile` affects test isolation and debugger startup behavior.

## Test/build signals
Tests should verify capabilities, client feature storage, source init option handling, and that later handlers respect negotiated features.
