# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/Inputs/unwind-via-stack-cfi.yaml

## Purpose
This minidump YAML fixture provides a Linux x86_64 stack and context for testing unwinding via Breakpad `STACK CFI` records.

## Important APIs/Data Structures
Important records are `ThreadList` with raw AMD64 context bytes, stack memory starting at `0x7FFD4BC15080`, `ModuleList` for `/tmp/unwind-via-stack-cfi`, `MemoryList`, `SystemInfo`, and `LinuxProcStatus`.

## Control Flow
The file encodes a stopped process state rather than source code. LLDB loads the dump, overlays Breakpad CFI from a matching `.syms` file, and walks stack frames from the saved register context and stack memory.

## Dependencies
It depends on minidump YAML conversion, LLDB's Linux/AMD64 minidump context parser, memory-list support, and Breakpad CFI symbol data.

## Integration Points
It integrates with Breakpad unwinding tests that validate LLDB frame reconstruction when unwind rules come from Breakpad symbols instead of DWARF or platform unwind info.

## Risks
The raw context and stack bytes must remain synchronized with expected return addresses and module ranges. Any endian, architecture, or base-address mismatch will cause frame reconstruction failures.

## Test and Build Signals
Downstream tests should produce the expected backtrace or unwind-plan output after `target symbols add`. Failures show as missing frames, wrong function names, or inability to read stack memory.
