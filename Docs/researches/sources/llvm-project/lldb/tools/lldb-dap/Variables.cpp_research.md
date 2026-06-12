# Research: sources/llvm-project/lldb/tools/lldb-dap/Variables.cpp

## Purpose

`Variables.cpp` implements lldb-dap variable-reference storage and variable materialization for scopes, expandable LLDB values, and persistent value lists. It converts LLDB `SBValue` and `SBValueList` data into DAP `Variable` and `Scope` objects while preserving references that clients can use for later expansion or location lookup.

## Important APIs and Data Structures

- `HasInnerVarref` decides whether a value needs a stored reference because it has children, points to code, or has a declaration.
- `DistinctNames`, `IsReservedName`, and `MakeVariablePresentationHints` help produce stable, unique, and UI-friendly variables.
- `VariableStoreImpl::CreateVariable` builds a protocol `Variable` from an `SBValue`.
- `VariableStoreImpl::MakeVariables` applies paging, formatting, duplicate-name handling, and name overrides.
- `ScopeStore` lazily loads locals, globals, or registers for a frame.
- `ExpandableValueStore` exposes children of one expandable value and optional synthetic `[raw]` child.
- `ExpandableValueListStore` exposes persistent lists such as REPL result values.
- `VariableReferenceStorage` owns temporary and permanent reference pools and resolves variable references back to stores.

## Control Flow

Frame insertion creates three temporary scope stores: Locals, Globals, and Registers. A variables request resolves its `variablesReference` to a store, then that store lazily loads LLDB values and converts the requested slice according to `start`, `count`, and optional hex formatting. Creating a variable may recursively insert the LLDB value into the appropriate pool if it is expandable or location-bearing. Temporary references are cleared when execution resumes; permanent references persist for the debug session.

## Dependencies

The file depends on `Variables.h`, `JSONUtils.h`, `LLDBUtils.h`, protocol request/type headers, `SBAPIExtras.h` range helpers, LLDB declaration/frame/value/value-list APIs, LLVM sequence, string, map, and error utilities, and standard containers.

## Integration Points

The code backs DAP `scopes`, `variables`, `evaluate`, value-location, and declaration-location features. It uses protocol reference-kind packing from `DAPTypes`, configuration flags such as `enableAutoVariableSummaries` and `enableSyntheticChildDebugging`, and helper functions such as `VariableDescription`, `ValuePointsToCode`, `PackLocation`, and `CreateUniqueVariableNameForDisplay`.

## Risks

Variable expansion can be expensive, so the code deliberately avoids `GetNumChildren` except for arrays or synthetic indexed children. Paging arithmetic assumes the requested `start` and `count` remain within the container's practical range. Synthetic `[raw]` insertion depends on LLDB value IDs and name overrides because cloning currently affects summaries. Register formatting mutates pointer-sized registers in the first register set. Reference exhaustion returns an invalid reference, so clients may lose expansion capability in very large sessions.

## Test and Build Signals

Signals include correct Locals, Globals, and Registers scopes, return value display in the top frame, stable expansion of arrays and synthetic children, correct `variablesReference`, declaration and value location references, hex formatting support, duplicate-name disambiguation, temporary-reference clearing on resume, and persistent REPL result expansion.
