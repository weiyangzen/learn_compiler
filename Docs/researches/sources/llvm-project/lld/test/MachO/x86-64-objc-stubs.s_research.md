# Research: sources/llvm-project/lld/test/MachO/x86-64-objc-stubs.s

## Purpose
This Mach-O lit test covers x86_64 Mach-O relocation/stub behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-otool, FileCheck, not.
- Symbols/directives/data keys: .section __TEXT,__objc_methname,cstring_literals, lselref1, .asciz "foo", lselref2, .asciz "bar", .section __DATA,__objc_selrefs,literal_pointers,no_dead_strip, .p2align 3, .quad lselref1, .quad lselref2, .globl _objc_msgSend, _objc_msgSend, .globl _main, _main.
- FileCheck/check prefixes: CHECK, CHECK-EMPTY, CHECK-NEXT, CHECK-SAME, ICF, ICF-EMPTY, ICF-NEXT, WARNING.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -arch x86_64 -lSystem -o %t.out %t.o; llvm-objdump --macho --section-headers %t.out > %t.txt; llvm-otool -vs __DATA __objc_selrefs %t.out >> %t.txt; ... (11 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-otool, FileCheck, not.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 11 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-EMPTY, CHECK-NEXT, CHECK-SAME, ICF, ICF-EMPTY.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 74 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld -arch x86_64 -lSystem -o %t.out %t.o; llvm-objdump --macho --section-headers %t.out > %t.txt; llvm-otool -vs __DATA __objc_selrefs %t.out >> %t.txt; ... (11 RUN directives total)
- Representative symbols/data:
  - `.section __TEXT,__objc_methname,cstring_literals`
  - `lselref1`
  - `.asciz "foo"`
  - `lselref2`
  - `.asciz "bar"`
  - `.section __DATA,__objc_selrefs,literal_pointers,no_dead_strip`
  - `.p2align 3`
  - `.quad lselref1`
  - `.quad lselref2`
  - `.globl _objc_msgSend`
- Representative checks:
  - `WARNING: warning: -objc_stubs_small is not yet implemented, defaulting to -objc_stubs_fast`
  - `CHECK: Sections:`
  - `CHECK: __got {{[0-9a-f]*}} [[#%x, GOTSTART:]] DATA`
  - `CHECK: __objc_selrefs {{[0-9a-f]*}} [[#%x, SELSTART:]] DATA`
  - `CHECK: Contents of (__DATA,__objc_selrefs) section`
  - `CHECK-NEXT: {{[0-9a-f]*}} __TEXT:__objc_methname:foo`
