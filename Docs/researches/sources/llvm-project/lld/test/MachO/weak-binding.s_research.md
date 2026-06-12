# Research: sources/llvm-project/lld/test/MachO/weak-binding.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm.
- Symbols/directives/data keys: .globl _weak_dysym, .weak_definition _weak_dysym, _weak_dysym, .quad 0x1234, .globl _weak_dysym_for_gotpcrel, .weak_definition _weak_dysym_for_gotpcrel, _weak_dysym_for_gotpcrel, .globl _weak_dysym_fn, .weak_definition _weak_dysym_fn, _weak_dysym_fn, .section __DATA,__thread_vars,thread_local_variables, .globl _weak_dysym_tlv, .weak_definition _weak_dysym_tlv, _weak_dysym_tlv, ... .
- FileCheck/check prefixes: CHAINED, CHAINED-EMPTY, CHAINED-NEXT, CHECK, CHECK-DAG, CHECK-EMPTY, CHECK-LABEL, CHECK-NEXT, COMMON, COMMON-NEXT, WEAK-INTERNAL-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; %lld -dylib %t/libfoo.o -o %t/libfoo.dylib; ... (11 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, FileCheck, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 11 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHAINED, CHAINED-EMPTY, CHAINED-NEXT, CHECK, CHECK-DAG, CHECK-EMPTY.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 172 lines.
- Split-file markers: #--- libfoo.s, #--- test.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; %lld -dylib %t/libfoo.o -o %t/libfoo.dylib; ... (11 RUN directives total)
- Representative symbols/data:
  - `.globl _weak_dysym`
  - `.weak_definition _weak_dysym`
  - `_weak_dysym`
  - `.quad 0x1234`
  - `.globl _weak_dysym_for_gotpcrel`
  - `.weak_definition _weak_dysym_for_gotpcrel`
  - `_weak_dysym_for_gotpcrel`
  - `.globl _weak_dysym_fn`
  - `.weak_definition _weak_dysym_fn`
  - `_weak_dysym_fn`
- Representative checks:
  - `CHAINED: SYMBOL TABLE:`
  - `CHAINED: [[#%x,WEAK_INT:]] l F __TEXT,__text _weak_internal{{$}}`
  - `COMMON: Contents of section __DATA_CONST,__got:`
  - `COMMON-NEXT: {{[0-9a-f]+}} {{[0-9a-f ]*[1-9a-f]+[0-9a-f ]*}}`
  - `CHECK: Contents of section __DATA,__la_symbol_ptr:`
  - `CHECK-NEXT: {{[0-9a-f]+}} {{[0-9a-f ]*[1-9a-f]+[0-9a-f ]*}}`
