# Research: sources/llvm-project/bolt/test/RISCV/fake-label-no-entry.c

## Purpose
- / Verify that unnamed symbols are not added as function entry points. Such / symbols are used by relocations in debugging sections. clang-format off / Verify that the binary indeed contains a fake label ".L0 " at _start.
- In this subset it represents `RISCV BOLT lit coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Functions/declarations detected: _start.

## Control Flow
- The lit flow is driven by RUN lines: RUN: %clang %cflags64 -g -Wl,-q -o %t %s | RUN: llvm-readelf -s %t | FileCheck %s --check-prefix=CHECK-ELF | RUN: llvm-bolt -o %t.bolt %t --print-cfg | FileCheck %s

## Dependencies
- Tools/macros visible in RUN lines: clang, %clang, llvm-bolt, FileCheck, llvm-readelf.

## Integration Points
- Belongs to RISCV BOLT lit coverage.
- Integrates with LLVM lit through in-file RUN directives and temporary `%t` artifacts.
- Integrates with FileCheck to pin observable BOLT, objdump, readelf, nm, or execution output.
- Directly invokes `llvm-bolt`, so failures map to binary analysis, CFG construction, relocation rewriting, layout, or emission.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 18 lines, 754 bytes.
- RUN directives: 3.
- FileCheck coverage uses CHECK-ELF-DAG, CHECK and samples expectations such as: CHECK-ELF-DAG: [[#%x,START:]] {{.*}} FUNC GLOBAL DEFAULT [[#%d,SECTION:]] _start{{$}}; CHECK-ELF-DAG: [[#%x,START]] {{.*}} NOTYPE LOCAL DEFAULT [[#SECTION]] .L0 {{$}}; CHECK: Binary Function "_start" after building cfg {; CHECK:  IsMultiEntry: 0
