# Research: sources/llvm-project/lld/test/MachO/weak-def-can-be-hidden.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-nm, llvm-objdump, FileCheck, not, split-file, rm.
- Symbols/directives/data keys: .globl _foo, .weak_definition _foo, _foo, .weak_def_can_be_hidden _foo, .private_extern _foo, .globl _bar, _bar.
- FileCheck/check prefixes: EXPORTS-NM, EXPORTS-NOT, HEADERS-NOT, WEAK-HEADERS, WEAK-NM, WEAK-WEAKBIND, WEAKBIND-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-foo.s -o %t/weak-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-autohide-foo.s -o %t/weak-autohide-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-foo-pe.s -o %t/weak-foo-pe.o; ... (26 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-nm, llvm-objdump, FileCheck, not, split-file, rm.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 26 RUN directive(s).
- FileCheck evidence: 10 representative local check line(s), prefixes EXPORTS-NM, EXPORTS-NOT, HEADERS-NOT, WEAK-HEADERS, WEAK-NM, WEAK-WEAKBIND.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 142 lines.
- Split-file markers: #--- weak-foo.s, #--- weak-autohide-foo.s, #--- weak-foo-pe.s, #--- weak-autohide-foo-pe.s, #--- ref-foo.s.
- Command summary: rm -rf %t; split-file %s %t; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-foo.s -o %t/weak-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-autohide-foo.s -o %t/weak-autohide-foo.o; llvm-mc -filetype=obj -triple=x86_64-apple-macos     %t/weak-foo-pe.s -o %t/weak-foo-pe.o; ... (26 RUN directives total)
- Representative symbols/data:
  - `.globl _foo`
  - `.weak_definition _foo`
  - `_foo`
  - `.weak_def_can_be_hidden _foo`
  - `.private_extern _foo`
  - `.globl _bar`
  - `_bar`
- Representative checks:
  - `EXPORTS-NOT: 0x{{0*}}[[#%X, FOO_ADDR]] _foo`
  - `EXPORTS-NM: (__TEXT,__text) non-external (was a private external) _foo`
  - `WEAKBIND-NOT: __got`
  - `WEAKBIND-NOT: __la_symbol_ptr`
  - `HEADERS-NOT: WEAK_DEFINES`
  - `HEADERS-NOT: BINDS_TO_WEAK`
