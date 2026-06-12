# Research: sources/llvm-project/lld/test/ELF/icf-preemptible.s
## Purpose
This file tests identical code folding (ICF) eligibility, equivalence, diagnostics, and interactions with sections, symbols, and relocations. Source comments emphasize: # Definitions are non-preemptible in an executable. EXE-NOT:  {{.}} EXE:      selected section {{.*}}:(.text.g1)

## Important APIs/Data Structures
- The core data structures are input sections, COMDAT groups, relocation equivalence classes, section flags/types, address-significance metadata, and `--print-icf-sections` output.
- Target coverage in this file is x86-64.
- Specific exercised features: identical code folding, shared object linking, PIE linking, ICF diagnostics.
- Notable sections/directives: `.text.f1`, `.text.f2`, `.text.g1`, `.text.g2`, `.text.g3`, `.text.h1`, `.text.h2`, `.text.h3`.
- Notable symbols/labels: `_start`, `f1`, `f2`, `g1`, `g2`, `g3`.
- Relocation or modifier cues: `@plt`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `ld.lld -pie %t.o --icf=all --print-icf-sections -o /dev/null | \`; `FileCheck --check-prefixes=EXE %s`; `ld.lld -shared %t.o --icf=all --print-icf-sections -o /dev/null | \`; `... (1 more RUN lines)`.
- Validation uses `FileCheck`.
- Expected outcomes include check prefixes: EXE, DSO.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `FileCheck`

## Integration Points
- Connects command-line ICF modes, symbol/relocation graph analysis, section liveness, linker scripts, and objdump/readobj/FileCheck validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- ICF is correctness-sensitive: folding sections with observable address identity, incompatible relocations, different output constraints, or special metadata can change program behavior.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 5 RUN line(s), 0 CHECK-related line(s), and 54 total source lines.
- Primary validation tools: `FileCheck`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
