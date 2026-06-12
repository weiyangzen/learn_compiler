# Research: sources/llvm-project/lld/test/MachO/x86-64-stubs.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, rm, mkdir.
- Symbols/directives/data keys: .globl _main, _main.
- FileCheck/check prefixes: CHECK, CHECK-DAG, CHECK-EMPTY, CHECK-LABEL, CHECK-NEXT, NO-PIE-NEXT, PIE-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; mkdir -p %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %p/Inputs/libhello.s   -o %t/libhello.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %p/Inputs/libgoodbye.s   -o %t/libgoodbye.o; %lld -dylib   -install_name @executable_path/libhello.dylib %t/libhello.o   -o %t/libhello.dylib; ... (14 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, rm, mkdir.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 14 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-DAG, CHECK-EMPTY, CHECK-LABEL, CHECK-NEXT, NO-PIE-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 79 lines.
- Command summary: rm -rf %t; mkdir -p %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %p/Inputs/libhello.s   -o %t/libhello.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %p/Inputs/libgoodbye.s   -o %t/libgoodbye.o; %lld -dylib   -install_name @executable_path/libhello.dylib %t/libhello.o   -o %t/libhello.dylib; ... (14 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
- Representative checks:
  - `CHECK-LABEL: SYMBOL TABLE:`
  - `CHECK: {{0*}}[[#%x, IMGLOADER:]] l {{.*}} __DATA,__data __dyld_private`
  - `CHECK-LABEL: Disassembly of section __TEXT,__text:`
  - `CHECK: callq 0x[[#%x, HELLO_STUB:]]`
  - `CHECK-NEXT: callq 0x[[#%x, GOODBYE_STUB:]]`
  - `NO-PIE-NEXT: segment section address type`
