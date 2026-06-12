# Research: sources/llvm-project/lldb/tools/lldb-dap/Variables.h

## Purpose

`Variables.h` declares the storage abstraction for lldb-dap variable references. It defines how scopes, expandable values, and persistent values are inserted, found, cleared, and served as DAP variables.

## Important APIs and Data Structures

- `ScopeKind` enumerates Locals, Globals, and Registers scope stores.
- `VariableStore` is the abstract interface for fetching protocol variables, finding a child by name, and optionally exposing the backing `SBValue`.
- `VariableReferenceStorage` owns all variable stores and exposes `CreateVariableReference`, `GetVariable`, `Insert`, `FindVariable`, `Clear`, and `GetVariableStore`.
- `ReferenceKindPool<Kind>` manages one reference namespace for temporary or permanent references.
- Temporary references represent values alive only while stopped; permanent references represent session-long values such as debug console results.

## Control Flow

Callers insert frames, values, or value lists and receive encoded `var_ref_t` handles. Later DAP requests pass those handles back; `VariableReferenceStorage` decodes the reference kind, locates the corresponding pool entry, and delegates variable production or lookup to the stored `VariableStore`. `Clear` resets only temporary storage.

## Dependencies

The header depends on forward adapter declarations, logging, DAP reference and request types, protocol types, LLDB frame/value/value-list APIs, and LLVM error handling.

## Integration Points

This storage is used by scopes and variables request handling, evaluation result handling, declaration/value location lookup, and logpoint or expression features that need to format or revisit an `SBValue`. It relies on `protocol::var_ref_t` and `protocol::ReferenceKind` to encode references in DAP-visible integers.

## Risks

The reference pools are explicitly non-copyable and non-movable, and store ownership through `unique_ptr`; callers must not keep stale raw `VariableStore *` beyond storage lifetime. Temporary references become invalid after `Clear`, matching DAP stop-state lifetime rules. Pool references start at one after applying the kind mask, so off-by-one mistakes would surface as wrong variable expansions. Reference exhaustion is possible at `k_max_variables_references`.

## Test and Build Signals

Signals include successful creation of scope variables, correct invalid-reference handling, permanent references surviving resume, temporary references clearing on resume, and stable child lookup by name for `setVariable`, evaluation, or location requests.
