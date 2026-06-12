# Research: sources/llvm-project/lld/test/MachO/unsorted-relocations.yaml

## Purpose
This Mach-O lit test covers unsorted Mach-O relocation records. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-objdump, yaml2obj, FileCheck, not, cat.
- Symbols/directives/data keys: FileHeader, LoadCommands, Sections, relocations, LinkEditData, NameList, StringTable.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: yaml2obj %s -o %t.o; %lld -dylib -o %t %t.o; llvm-objdump --macho -d %t | FileCheck %s

## Dependencies
- Tooling: %lld, llvm-mc, llvm-objdump, yaml2obj, FileCheck, not, cat.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.
- YAML object records are consumed by `yaml2obj` or produced/checked with `obj2yaml`.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 3 RUN directive(s).
- FileCheck evidence: 6 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 109 lines.
- Command summary: yaml2obj %s -o %t.o; %lld -dylib -o %t %t.o; llvm-objdump --macho -d %t | FileCheck %s
- Representative symbols/data:
  - `FileHeader`
  - `LoadCommands`
  - `Sections`
  - `relocations`
  - `LinkEditData`
  - `NameList`
  - `StringTable`
- Representative checks:
  - `CHECK: _foo:`
  - `CHECK-NEXT: movq _bar(%rip), %rax`
  - `CHECK-NEXT: _bar:`
  - `CHECK-NEXT: movq _baz(%rip), %rax`
  - `CHECK-NEXT: _baz:`
  - `CHECK-NEXT: movq _foo(%rip), %rax`
