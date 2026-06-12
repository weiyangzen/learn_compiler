# Research: sources/llvm-project/lld/test/ELF/icf-safe.s
## Purpose
This file tests identical code folding (ICF) eligibility, equivalence, diagnostics, and interactions with sections, symbols, and relocations. Source comments emphasize: # Exported symbols are suppressed for ICF when dynamic linking is enabled. With --icf=all address-significance implies keep-unique only for rodata, not ALL-NOT:  {{.}}

## Important APIs/Data Structures
- The core data structures are input sections, COMDAT groups, relocation equivalence classes, section flags/types, address-significance metadata, and `--print-icf-sections` output.
- Target coverage in this file is x86-64.
- Specific exercised features: identical code folding, shared object linking, dynamic symbol export policy, ICF diagnostics, post-assembly object mutation.
- Notable sections/directives: `.text.f1`, `.text.f2`, `.text.f3`, `.text.f4`, `.rodata.g1`, `.rodata.g2`, `.rodata.g3`, `.rodata.g4`, `.rodata.l1`, `.rodata.l2`, `.rodata.l3`, `.rodata.l4`.
- Notable symbols/labels: `_start`, `f1`, `f2`, `f3`, `f4`, `g1`, `g2`, `g3`, `g4`, `l1`, `l2`, `l3`, `l4`, `h1`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then mutates object metadata with `llvm-objcopy`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %S/Inputs/shared.s -o %ta.o`; `ld.lld -shared -soname=ta %ta.o -o %ta.so`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1.o`; `llvm-objcopy %t1.o %t1copy.o`; `... (11 more RUN lines)`.
- Validation uses `FileCheck`.
- Expected outcomes include check prefixes: EXPORT, ALL, ALL-EXPORT, SH_LINK_0; absence checks guard against unwanted output.

## Dependencies
- requires `x86`
- target triples `x86_64`, `x86_64-unknown-linux`
- external/input fixtures `shared.s`, `icf-safe.s`
- tools `llvm-mc`, `ld.lld`, `llvm-objcopy`, `FileCheck`

## Integration Points
- Connects command-line ICF modes, symbol/relocation graph analysis, section liveness, linker scripts, and objdump/readobj/FileCheck validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- ICF is correctness-sensitive: folding sections with observable address identity, incompatible relocations, different output constraints, or special metadata can change program behavior.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 15 RUN line(s), 12 CHECK-related line(s), and 176 total source lines.
- Primary validation tools: `FileCheck`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
