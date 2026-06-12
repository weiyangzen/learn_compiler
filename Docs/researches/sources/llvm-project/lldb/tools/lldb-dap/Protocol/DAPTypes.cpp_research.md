# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/DAPTypes.cpp

## Purpose
This file implements JSON conversion for lldb-dap private protocol types that are not direct public DAP schema objects.

## Important APIs/Data Structures
- `fromJSON(var_ref_t)` decodes encoded variable references from integers.
- `PersistenceData` serializes module path and symbol name used for persistent source identity.
- `SourceLLDBData` wraps optional persistence data under adapter data.
- `Symbol` maps LLDB symbol properties, including symbol type, addresses, size, and name, to JSON.

## Control Flow
Each conversion uses LLVM JSON helpers. Variable references require an integer and report an error otherwise. Persistence and source adapter data map optional fields. Symbol parsing reads a string symbol type and converts it with `lldb::SBSymbol::GetTypeFromString`; serialization converts the enum back with `GetTypeAsString`.

## Dependencies
The file depends on `Protocol/DAPTypes.h`, LLDB `SBSymbol`, LLDB enum definitions, and LLVM JSON support.

## Integration Points
`var_ref_t` is used by variable, evaluate, setVariable, and data-breakpoint request/response types. `SourceLLDBData` is embedded in protocol `Source.adapterData` to carry lldb-specific source persistence. `Symbol` is used by module-symbol responses.

## Risks
Symbol type conversion trusts LLDB string mappings; unknown strings become LLDB's invalid symbol type without an explicit error in this file. `toJSON(Symbol)` always emits `loadAddress`, even when optional, relying on LLVM JSON optional handling.

## Test/Build Signals
Tests should cover variable-reference round trips, missing optional persistence data, source adapter data, and symbol type string conversion. Build coverage requires LLDB symbol APIs and protocol headers.
