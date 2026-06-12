# Research: sources/llvm-project/lldb/tools/lldb-dap/Protocol/DAPTypes.h

## Purpose
This header declares lldb-dap private protocol types, especially encoded variable references and lldb-specific source/symbol metadata.

## Important APIs/Data Structures
- `ReferenceKind` distinguishes temporary, permanent, and invalid variable stores.
- `var_ref_t` packs reference kind and reference number into a 32-bit DAP `variablesReference`.
- `PersistenceData` stores module path and symbol name for durable source lookup.
- `SourceLLDBData` carries lldb-specific adapter data for sources.
- `Symbol` models LLDB symbol-table records for module-symbol requests.

## Control Flow
The header defines `var_ref_t` construction and unpacking inline. A masked 32-bit value is split into reference bits and kind bits; `Kind()` validates only temporary and permanent values; `AsUInt32()` recombines them for DAP serialization.

## Dependencies
It depends on protocol base strings, LLDB address/definition types, LLVM JSON, and C++ optional/cstdint. Static assertions guarantee `var_ref_t` remains exactly the size expected by DAP integer fields.

## Integration Points
Variable references produced by scopes/evaluate/variables/setVariable flow through this type. `SourceLLDBData` connects source objects to adapter-specific persistence. `Symbol` supports module-symbol extension responses.

## Risks
The bit-field layout intentionally constrains maximum references; changing `ReferenceKind` size or bit allocation can break persisted/reference compatibility. `Kind()` protects consumers from invalid encoded kinds, but callers must check it before using the reference.

## Test/Build Signals
Tests should verify `var_ref_t` encoding boundaries, invalid kind detection, no-child and invalid sentinel values, and JSON round trips for private types. Build signals include the static assertions and all consumers compiling against the packed representation.
