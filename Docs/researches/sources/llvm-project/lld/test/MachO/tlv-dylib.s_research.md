# Research: sources/llvm-project/lld/test/MachO/tlv-dylib.s

## Purpose
This Mach-O lit test covers Mach-O thread-local variable descriptors, sections, binds, and rebases. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-otool, FileCheck, not, split-file, rm, cat.
- Symbols/directives/data keys: .section __DATA,__thread_vars,thread_local_variables, .globl _foo, _bar, _baz, _foo, _bar, _baz, .globl _main, _main, .section __DATA,__thread_data,thread_local_regular, _tfoo$tlv$init, .quad 123, .globl _tfoo, _tbar, _tfoo, .quad __tlv_bootstrap, .quad 0, ... .
- FileCheck/check prefixes: CHAINED-NOT, CHECK, CHECK-DAG, CHECK-LABEL, CHECK-NEXT, DYLIB, DYLIB-EMPTY, DYLIB-NEXT, FLAGS, FLAGS-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libtlv.s -o %t/libtlv.o; %lld -dylib -install_name @executable_path/libtlv.dylib   -lSystem -o %t/libtlv.dylib %t/libtlv.o; llvm-objdump --macho --exports-trie --rebase %t/libtlv.dylib |   FileCheck %s --check-prefix=DYLIB; ... (10 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-otool, FileCheck, not, split-file, rm, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 10 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHAINED-NOT, CHECK, CHECK-DAG, CHECK-LABEL, CHECK-NEXT, DYLIB.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 145 lines.
- Split-file markers: #--- libtlv.s, #--- test.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libtlv.s -o %t/libtlv.o; %lld -dylib -install_name @executable_path/libtlv.dylib   -lSystem -o %t/libtlv.dylib %t/libtlv.o; llvm-objdump --macho --exports-trie --rebase %t/libtlv.dylib |   FileCheck %s --check-prefix=DYLIB; ... (10 RUN directives total)
- Representative symbols/data:
  - `.section __DATA,__thread_vars,thread_local_variables`
  - `.globl _foo, _bar, _baz`
  - `_foo`
  - `_bar`
  - `_baz`
  - `.globl _main`
  - `_main`
  - `.section __DATA,__thread_data,thread_local_regular`
  - `_tfoo$tlv$init`
  - `.quad 123`
- Representative checks:
  - `DYLIB: Rebase table:`
  - `DYLIB-NEXT: segment section address type`
  - `DYLIB-EMPTY:`
  - `CHAINED-NOT: __thread_vars`
  - `CHECK: movq [[#]](%rip), %rax ## 0x[[#%x, FOO:]]`
  - `CHECK-NEXT: movq [[#]](%rip), %rax ## 0x[[#%x, BAR:]]`
