# Research: sources/llvm-project/lldb/include/lldb/lldb-private-enumerations.h

## Purpose
`lldb-private-enumerations.h` defines internal LLDB enum contracts used by debugger control logic, command parsing, address classification, statistics, logging, history threads, and watchpoint hardware selection.

## Important APIs/Data Structures
Key enums include `StepType`, `AddressType`, `AddressClass`, `Vote`, `ArchitectureType`, `VarSetOperationType`, `ArgumentRepetitionType`, `SortOrder`, `LazyBool`, `InstructionType`, `FormatCategoryItem`, `ExecutionPolicy`, `LineStatus`, `CompilerContextKind`, `StatisticKind`, `LogHandlerKind`, `LoadDependentFiles`, `IterationAction`, `HistoryPCType`, `SelectMostRelevant`, `InterruptionControl`, and `WatchpointHardwareFeature`. `CompilerContextKind` and `WatchpointHardwareFeature` are bitmask-style enums. `GetStatDescription` maps statistic IDs to text, and an LLVM `format_provider` formats `Vote`.

## Control Flow
The only executable logic is simple switch-based formatting: `GetStatDescription` returns strings for known `StatisticKind` values, and the `format_provider<lldb_private::Vote>` writes human-readable vote text. Everything else is compile-time enum definition.

## Dependencies
It depends on public `lldb-enumerations.h`, LLVM bitmask helpers, `llvm::StringRef`, LLVM format providers, and `llvm::raw_ostream`.

## Integration Points
The header is included by `lldb-private.h` and `lldb-private-interfaces.h`. It feeds command option handling, stepping plans, expression execution policy, module loading behavior, compiler context filtering, logging setup, statistics collection, and watchpoint resource planning.

## Risks
Enum numeric values may be persisted, logged, or used in switch statements outside this file. Reordering or removing values can silently change behavior. Bitmask enums need correct largest-value markers; adding values outside the mask assumptions can break bit operations. `GetStatDescription` must be kept in sync with `StatisticKind`.

## Test/Build Signals
Compiler warnings for non-exhaustive switches and failures in code using bitmask operators are strong signals. Runtime signals include incorrect stepping, address classification, logging handler selection, statistic labels, or watchpoint capability decisions.
