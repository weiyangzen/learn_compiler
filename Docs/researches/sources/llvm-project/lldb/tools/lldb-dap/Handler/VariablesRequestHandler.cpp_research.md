# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/VariablesRequestHandler.cpp

## Purpose
This handler implements DAP `variables`, retrieving child variables for a previously issued `variablesReference`.

## Important APIs/Data Structures
- `VariablesRequestHandler::Run` consumes `VariablesArguments` and returns `VariablesResponseBody`.
- `protocol::var_ref_t` encodes the reference kind and numeric reference.
- `dap.reference_storage.GetVariableStore` selects the temporary or permanent `VariableStore`.
- `VariableStore::GetVariables(arguments)` performs filtering, paging, and child conversion.

## Control Flow
The handler validates the encoded reference kind first. It then resolves the corresponding variable store from adapter reference storage. Invalid references return hidden-user `DAPError`s. For valid stores it delegates variable expansion to `GetVariables`, propagates any LLVM error, and wraps the resulting `Variable` vector in a response body.

## Dependencies
The file depends on `DAP.h`, `DAPError.h`, protocol DAP/request types, and `Variables.h` for `VariableStore`. It also includes `EventHelper.h`, matching the request-handler include pattern.

## Integration Points
This is the consumer side of references created by scopes, evaluate, setVariable, and variable expansion. Its behavior is tightly coupled to `var_ref_t` bit packing and the reference-storage lifetime model for suspended states.

## Risks
All detailed child retrieval behavior is delegated, so this handler mainly protects against invalid reference kinds or missing stores. If a stale reference still decodes as a valid kind but no longer exists, the user receives the same invalid-reference error. Paging and filter correctness depends on `VariableStore`.

## Test/Build Signals
Tests should cover invalid kind, missing store, named/indexed filters, paging arguments, and propagation of store errors. Build coverage requires `Protocol/DAPTypes.h`, `Protocol/ProtocolRequests.h`, and `Variables.h`.
