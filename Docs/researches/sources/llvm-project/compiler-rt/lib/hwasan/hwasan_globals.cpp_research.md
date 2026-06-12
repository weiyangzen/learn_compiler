# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_globals.cpp

## Purpose
This file discovers HWASan global-variable descriptors embedded in ELF PT_NOTE segments and validates code-model constraints for DSOs with instrumented globals.

## Important APIs/Data Structures
The public function is `HwasanGlobalsFor`. Internal data includes note type `NT_LLVM_HWASAN_GLOBALS` and `hwasan_global_note`, which stores relative begin/end pointers to the descriptor array. `CheckCodeModel` validates loaded object size and address range.

## Control Flow
`HwasanGlobalsFor` iterates program headers looking for `PT_NOTE`, then walks notes until it finds an LLVM HWASan globals note. It resolves the descriptor range via relative pointers. If descriptors are present, it checks that the library fits HWASan code-model assumptions, then returns the descriptor array.

## Dependencies
It depends on `hwasan_globals.h` and sanitizer `ArrayRef`. It uses ELF program-header and note conventions through types included by the header.

## Integration Points
`hwasan.cpp` calls this when initializing loaded globals, handling static init, loading libraries, unloading libraries, and report-time global size lookup.

## Risks
ELF note parsing relies on correct alignment and relative offsets. Code-model failures are fatal at runtime. Incorrect descriptor ranges would poison wrong global memory or miss globals.

## Test/Build Signals
Global-instrumentation tests and dynamic-library load/unload tests validate descriptor parsing. Build success confirms ELF type availability on supported platforms.
