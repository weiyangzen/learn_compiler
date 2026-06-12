# Research: sources/llvm-project/lld/test/MachO/weak-alias-override.s

## Purpose
This Mach-O lit test covers weak definitions, weak references, weak imports, aliases, binding, and visibility. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, llvm-nm, FileCheck, not, split-file, rm, mkdir.
- Symbols/directives/data keys: .section __TEXT,__const, .globl _placeholder_int, .weak_definition _placeholder_int, _placeholder_int, .globl _weak_a, .weak_definition _weak_a, .globl _weak_b, .weak_definition _weak_b, .globl _s, _s, .quad _weak_a, .quad _weak_b, .globl _strong_a, _strong_a, ... .
- FileCheck/check prefixes: NM_ALONE, NM_WITH_A, NM_WITH_AB, NM_WITH_AB_BAD, NM_WITH_AB_BAD-NOT, NM_WITH_A_BAD, NM_WITH_A_BAD-NOT, NM_WITH_B, NM_WITH_B_BAD, NM_WITH_B_BAD-NOT.
- Feature annotations: REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: rm -rf %t; split-file %s %t; mkdir -p %t/bin; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/weak.o %t/weak.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/strong_a.o %t/strong_a.s; ... (16 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, llvm-nm, FileCheck, not, split-file, rm, mkdir.
- Lit constraints: REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Run with lit; this file has 16 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes NM_ALONE, NM_WITH_A, NM_WITH_AB, NM_WITH_AB_BAD, NM_WITH_AB_BAD-NOT, NM_WITH_A_BAD.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 98 lines.
- Split-file markers: #--- weak.s, #--- strong_a.s, #--- strong_b.s.
- Command summary: rm -rf %t; split-file %s %t; mkdir -p %t/bin; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/weak.o %t/weak.s; llvm-mc -filetype=obj -triple=x86_64-apple-macos -o %t/strong_a.o %t/strong_a.s; ... (16 RUN directives total)
- Representative symbols/data:
  - `.section __TEXT,__const`
  - `.globl _placeholder_int`
  - `.weak_definition _placeholder_int`
  - `_placeholder_int`
  - `.globl _weak_a`
  - `.weak_definition _weak_a`
  - `.globl _weak_b`
  - `.weak_definition _weak_b`
  - `.globl _s`
  - `_s`
- Representative checks:
  - `NM_ALONE: [[#%x, P_ADDR:]] (__TEXT,__const) weak external _placeholder_int`
  - `NM_ALONE: [[#P_ADDR]] (__TEXT,__const) weak external _weak_a`
  - `NM_ALONE: [[#P_ADDR]] (__TEXT,__const) weak external _weak_b`
  - `NM_WITH_A: [[#%x, P_ADDR:]] (__TEXT,__const) weak external _placeholder_int`
  - `NM_WITH_A: [[#%x, A_ADDR:]] (__TEXT,__const) external _strong_a`
  - `NM_WITH_A: [[#A_ADDR]] (__TEXT,__const) external _weak_a`
