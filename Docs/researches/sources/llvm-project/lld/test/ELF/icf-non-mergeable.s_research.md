# Research: sources/llvm-project/lld/test/ELF/icf-non-mergeable.s
## Purpose
This file tests identical code folding (ICF) eligibility, equivalence, diagnostics, and interactions with sections, symbols, and relocations. Source comments emphasize: This file contains two functions. They are themselves identical but because they have relocations against different data sections they are not mergeable.

## Important APIs/Data Structures
- The core data structures are input sections, COMDAT groups, relocation equivalence classes, section flags/types, address-significance metadata, and `--print-icf-sections` output.
- Target coverage in this file is x86-64.
- Specific exercised features: identical code folding, ICF diagnostics.
- Notable sections/directives: `.text.f1`, `.text.f2`.
- Notable symbols/labels: `_start`, `f1`, `f2`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t1`; `llvm-mc -filetype=obj -triple=x86_64-unknown-linux \`; `%p/Inputs/icf-non-mergeable.s -o %t2`; `ld.lld %t1 %t2 -o /dev/null --icf=all --print-icf-sections | count 0`.
- Validation uses `count`.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- external/input fixtures `icf-non-mergeable.s`
- tools `llvm-mc`, `ld.lld`, `count`

## Integration Points
- Connects command-line ICF modes, symbol/relocation graph analysis, section liveness, linker scripts, and objdump/readobj/FileCheck validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- ICF is correctness-sensitive: folding sections with observable address identity, incompatible relocations, different output constraints, or special metadata can change program behavior.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 4 RUN line(s), 0 CHECK-related line(s), and 25 total source lines.
- Primary validation tools: `count`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
