# Research: sources/llvm-project/lld/test/MachO/tlv.s

## Purpose
This Mach-O lit test covers Mach-O thread-local variable descriptors, sections, binds, and rebases. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-otool, FileCheck, not, split-file, rm, cat.
- Symbols/directives/data keys: .globl _main, _main, .section __DATA,__thread_data,thread_local_regular, _foo$tlv$init, .quad 123, .section __DATA,more_thread_data,thread_local_regular, _bar$tlv$init, .section __DATA,__thread_vars,thread_local_variables, .globl _foo, _bar, _foo, .quad __tlv_bootstrap, .quad 0, .quad _foo$tlv$init, _bar, ... .
- FileCheck/check prefixes: HEADER, LINKEDIT, LINKEDIT-EMPTY, LINKEDIT-NEXT, REG, REG-NEXT, REG-TBSS-TLVP, REG-TBSS-TLVP-NEXT, REG-TLVP, REG-TLVP-NEXT, SECTIONS, SECTIONS-NEXT, ... .
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/regular.s -o %t/regular.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/tbss.s -o %t/tbss.o; %lld -lSystem -no_pie -o %t/regular-no-pie %t/regular.o; ... (20 RUN directives total)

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
- Run with lit; this file has 20 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes HEADER, LINKEDIT, LINKEDIT-EMPTY, LINKEDIT-NEXT, REG, REG-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 133 lines.
- Split-file markers: #--- regular.s, #--- tbss.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/regular.s -o %t/regular.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/tbss.s -o %t/tbss.o; %lld -lSystem -no_pie -o %t/regular-no-pie %t/regular.o; ... (20 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
  - `.section __DATA,__thread_data,thread_local_regular`
  - `_foo$tlv$init`
  - `.quad 123`
  - `.section __DATA,more_thread_data,thread_local_regular`
  - `_bar$tlv$init`
  - `.section __DATA,__thread_vars,thread_local_variables`
  - `.globl _foo, _bar`
  - `_foo`
- Representative checks:
  - `HEADER: MH_HAS_TLV_DESCRIPTORS`
  - `REG: <_main>:`
  - `REG-NEXT: leaq {{.*}}(%rip), %rax ## {{.*}} <_foo>`
  - `REG-NEXT: leaq {{.*}}(%rip), %rax ## {{.*}} <_bar>`
  - `REG-NEXT: retq`
  - `TBSS: <_f>:`
