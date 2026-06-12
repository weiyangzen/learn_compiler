# Research: sources/llvm-project/lld/test/MachO/weak-private-extern.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, llvm-readobj, FileCheck, not, diff, cat.
- Symbols/directives/data keys: .globl _use, _use, .private_extern _weak_private_extern, .globl _weak_private_extern, .weak_definition _weak_private_extern, _weak_private_extern, .private_extern _weak_private_extern_gotpcrel, .globl _weak_private_extern_gotpcrel, .weak_definition _weak_private_extern_gotpcrel, _weak_private_extern_gotpcrel, .quad 0x1234.
- FileCheck/check prefixes: CHECK-NOT, HEADERS-NOT, SYMS-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; %lld -dylib %t.o -o %t.dylib -lSystem; llvm-objdump --macho --bind --weak-bind %t.dylib | FileCheck %s; llvm-objdump --macho --private-header %t.dylib |     FileCheck --check-prefix=HEADERS %s; ... (5 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, llvm-readobj, FileCheck, not, diff, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 5 RUN directive(s).
- FileCheck evidence: 5 representative local check line(s), prefixes CHECK-NOT, HEADERS-NOT, SYMS-NOT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 41 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-macos %s -o %t.o; %lld -dylib %t.o -o %t.dylib -lSystem; llvm-objdump --macho --bind --weak-bind %t.dylib | FileCheck %s; llvm-objdump --macho --private-header %t.dylib |     FileCheck --check-prefix=HEADERS %s; ... (5 RUN directives total)
- Representative symbols/data:
  - `.globl _use`
  - `_use`
  - `.private_extern _weak_private_extern`
  - `.globl _weak_private_extern`
  - `.weak_definition _weak_private_extern`
  - `_weak_private_extern`
  - `.private_extern _weak_private_extern_gotpcrel`
  - `.globl _weak_private_extern_gotpcrel`
  - `.weak_definition _weak_private_extern_gotpcrel`
  - `_weak_private_extern_gotpcrel`
- Representative checks:
  - `CHECK-NOT: __got`
  - `CHECK-NOT: __la_symbol_ptr`
  - `HEADERS-NOT: WEAK_DEFINES`
  - `HEADERS-NOT: BINDS_TO_WEAK`
  - `SYMS-NOT: WeakDef (0x80)`
