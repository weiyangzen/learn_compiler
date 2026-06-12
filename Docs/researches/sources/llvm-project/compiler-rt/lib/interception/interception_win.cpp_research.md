# Research: sources/llvm-project/compiler-rt/lib/interception/interception_win.cpp

## Purpose

`interception_win.cpp` implements Windows sanitizer interception by dynamically patching function entry points or import address tables. It also provides Windows versions of dynamic-library lookup helpers.

## Important APIs and Data Structures

Public APIs include `DynamicLoaderAvailable`, `OpenLibrary`, `LookupSymbol`, `LookupSymbolDefault`, `OverrideFunction`, `OverrideImportedFunction`, `InternalGetProcAddress`, `SetErrorReportCallback`, `TestOnlyReleaseTrampolineRegions`, and `TestOnlyGetInstructionSize`. Important internals include `TrampolineMemoryRegion`, `RVAPtr<T>`, instruction-length decoding, memory protection helpers, and branch-writing helpers.

## Control Flow

Library lookup wraps `GetModuleHandleA`, `LoadLibraryA`, and `GetProcAddress`. Function overriding tries several patching strategies: x86 detour prefix, existing redirect jump, hot patch area, then trampoline overwrite. Trampoline setup copies enough original instructions, relocates relative operands, appends a branch back, and writes a branch from the original function to the interceptor. Name-based override scans known CRT/system DLLs via manually parsed PE export tables. Import override walks a module's import descriptors and swaps the matching IAT entry.

## Dependencies

The file depends on Windows APIs, `psapi.h`, PE image structures, sanitizer platform macros, executable memory allocation, and target-specific x86/x64/ARM64 instruction assumptions.

## Integration Points

`interception_win.h` exposes these functions and maps `INTERCEPT_FUNCTION_WIN` to address- or name-based overrides. Windows sanitizer runtimes use it to intercept CRT and selected DLL imports before normal runtime initialization can safely call `GetProcAddress`.

## Risks

Instruction decoding is intentionally partial. Unsupported prologues, short jumps into copied ranges, 2GB x64 branch limits, memory-protection failures, forwarded exports, and repeated patching are all sensitive. IAT patching currently changes four bytes, which is architecture-sensitive.

## Test/Build Signals

Signals include Windows unit tests for detour, redirect, hot patch, trampoline, repeated patch failure, PE export lookup, empty export tables, unsupported-instruction reporting, and instruction-size decoding across x86/x64 fixtures.
