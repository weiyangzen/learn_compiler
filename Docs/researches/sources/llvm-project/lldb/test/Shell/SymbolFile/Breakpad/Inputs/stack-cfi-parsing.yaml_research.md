# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/Inputs/stack-cfi-parsing.yaml

## Purpose
This minidump YAML fixture supports Breakpad CFI parsing tests. It supplies a Linux x86_64 dump with one thread and one module so LLDB can attach Breakpad stack CFI data from an external symbol file.

## Important APIs/Data Structures
The main records are `--- !minidump`, `Streams`, `ThreadList`, `ModuleList`, `SystemInfo`, and `LinuxProcStatus`. The module is based at `0x400000` and carries a CodeView record used for module identity.

## Control Flow
There is no source control flow. The test converts the YAML to a minidump, loads it as a core file, adds Breakpad symbols, and asks LLDB to parse/show unwind information.

## Dependencies
It depends on `yaml2obj` minidump support, LLDB core/minidump loading, and Breakpad symbol files that match the module record.

## Integration Points
It integrates with LLDB's Breakpad symbol-file plugin and unwind-plan generation from Breakpad `STACK CFI` records.

## Risks
Thread context and module identity are compact synthetic data. If CodeView bytes or base addresses drift from the companion `.syms`, LLDB will not associate the intended CFI.

## Test and Build Signals
Success is indicated by LLDB loading the generated minidump and displaying the expected symbol-file unwind plan after adding Breakpad symbols.
