# Research: sources/llvm-project/lld/test/ELF/icf-keep-unique.s
## Purpose
This file tests identical code folding (ICF) eligibility, equivalence, diagnostics, and interactions with sections, symbols, and relocations. Source comments emphasize: Base case, expect only .text.f1 to be kept With --keep-unique f2, f4 and f5 we expect only f3 and f5 to be removed. f5 is not matched by --keep-unique as it is a local symbol.

## Important APIs/Data Structures
- The core data structures are input sections, COMDAT groups, relocation equivalence classes, section flags/types, address-significance metadata, and `--print-icf-sections` output.
- Target coverage in this file is x86-64.
- Specific exercised features: identical code folding, ICF diagnostics, negative diagnostic checking.
- Notable sections/directives: `.text.f1`, `.text.f2`, `.text.f3`, `.text.f4`, `.text.f5`.
- Notable symbols/labels: `_start`, `f1`, `f2`, `f3`, `f4`, `f5`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; `ld.lld %t -o %t2 --icf=all --print-icf-sections | FileCheck %s`; `ld.lld %t -o %t2 --keep-unique f2 --keep-unique f4 --keep-unique f5 --icf=all --print-icf-sections 2>&1 | FileCheck %s -check-prefix=CHECK-KEEP`.
- Validation uses `FileCheck`.
- Expected outcomes include expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `FileCheck`

## Integration Points
- Connects command-line ICF modes, symbol/relocation graph analysis, section liveness, linker scripts, and objdump/readobj/FileCheck validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- ICF is correctness-sensitive: folding sections with observable address identity, incompatible relocations, different output constraints, or special metadata can change program behavior.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 3 RUN line(s), 10 CHECK-related line(s), and 43 total source lines.
- Primary validation tools: `FileCheck`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
