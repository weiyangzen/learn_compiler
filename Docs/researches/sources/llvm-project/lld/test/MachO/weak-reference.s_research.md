# Research: sources/llvm-project/lld/test/MachO/weak-reference.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, obj2yaml, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .globl _foo, _foo_fn, _weak_foo, _weak_foo_fn, .weak_definition _weak_foo, _weak_foo_fn, _foo, _foo_fn, _weak_foo, _weak_foo_fn, .section __DATA,__thread_vars,thread_local_variables, .globl _foo_tlv, _foo_tlv, .globl _main, .weak_reference _foo_fn, _foo, _weak_foo, _weak_foo_fn, _foo_tlv, _main, .quad _foo, .quad _weak_foo, ... .
- FileCheck/check prefixes: BIND, BIND-NEXT, CHAINED, CHAINED-NEXT, INVALID, STRONG-BIND, STRONG-BIND-NEXT, STRONG-CHAINED, STRONG-CHAINED-NEXT, STRONG-YAML, STRONG-YAML-NEXT, SYMS, ... .
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/strongref.s -o %t/strongref.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; ... (45 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, obj2yaml, FileCheck, not, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 45 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes BIND, BIND-NEXT, CHAINED, CHAINED-NEXT, INVALID, STRONG-BIND.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 179 lines.
- Split-file markers: #--- libfoo.s, #--- test.s, #--- strongref.s, #--- invalid.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/libfoo.s -o %t/libfoo.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/strongref.s -o %t/strongref.o; llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/test.s -o %t/test.o; ... (45 RUN directives total)
- Representative symbols/data:
  - `.globl _foo, _foo_fn, _weak_foo, _weak_foo_fn`
  - `.weak_definition _weak_foo, _weak_foo_fn`
  - `_foo`
  - `_foo_fn`
  - `_weak_foo`
  - `_weak_foo_fn`
  - `.section __DATA,__thread_vars,thread_local_variables`
  - `.globl _foo_tlv`
  - `_foo_tlv`
  - `.globl _main`
- Representative checks:
  - `SYMS: SYMBOL TABLE:`
  - `BIND: Bind table:`
  - `BIND-NEXT: segment section address type addend dylib symbol`
  - `BIND: Lazy bind table:`
  - `BIND-NEXT: segment section address dylib symbol`
  - `CHAINED: dyld information:`
