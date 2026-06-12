# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Breakpad/unwind-via-stack-win-no-memory-info.yaml

## Purpose
This YAML shell test verifies Windows x86 Breakpad unwinding when the minidump lacks `MemoryInfoList`. It ensures LLDB can still produce a bounded backtrace by using stack data and Breakpad symbols.

## Important APIs/Data Structures
The file has two YAML documents: a `--- !minidump` with thread, modules, stack memory, system info, and misc info; and a `--- !COFF` executable image. The minidump deliberately omits memory-info ranges.

## Control Flow
The test converts document 1 to a dump and document 2 to an `.exe`, loads both in LLDB, adds `Inputs/unwind-via-raSearch.syms`, and runs `thread backtrace`.

## Dependencies
It requires `x86`, `yaml2obj`, LLDB's Windows x86 minidump and COFF loaders, and Breakpad return-address-search symbols.

## Integration Points
It integrates minidump loading, COFF image loading, Breakpad symbols, and LLDB stack unwinding fallback behavior when memory-region metadata is absent.

## Risks
Without memory-info validation, return-address search can over-unwind if bounds are wrong. The `CHECK-NOT: frame` assertion makes frame count an important behavioral contract.

## Test and Build Signals
Expected output is exactly the checked backtrace frames: `many_pointer_args`, `call_many + 105`, `main + 5`, and a final `kernel32.dll` frame with no extra frames.
