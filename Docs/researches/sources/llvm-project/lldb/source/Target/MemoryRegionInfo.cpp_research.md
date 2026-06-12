# Research: sources/llvm-project/lldb/source/Target/MemoryRegionInfo.cpp

## Purpose
Defines formatted output for `MemoryRegionInfo` and `LazyBool`, making region diagnostics readable in logs, tests, and command output.

## Important APIs/data structures
The `operator<<` overload prints range, read/write/execute flags, mapped state, name, flash/blocksize/tagged/stack/shadow-stack/protection-key fields. `llvm::format_provider<LazyBool>` maps lazy booleans to full words or compact markers.

## Control flow
Formatting is direct: the stream operator delegates to `llvm::formatv`, and the format provider switches on `eLazyBoolNo`, `eLazyBoolYes`, and `eLazyBoolDontKnow`.

## Dependencies
Depends on `MemoryRegionInfo`, LLVM raw streams, `formatv`, and LLDB `LazyBool`.

## Integration points
Used by target memory-region commands, logging, and tests comparing formatted memory-region metadata.

## Risks
Output stability matters because tests may compare exact strings. The compact `LazyBool` format depends on whether a custom option character is passed.

## Test/build signals
Signals include memory-region formatting tests and compile coverage for LLVM format-provider integration.
