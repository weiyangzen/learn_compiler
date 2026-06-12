# Research: sources/llvm-project/lld/test/ELF/incompatible-section-flags.s
## Purpose
This file validates diagnostics for incompatible ELF inputs, including archive members, machine types, section flags, or section types.

## Important APIs/Data Structures
- The relevant structures are ELF file headers, archive member metadata, section headers, section flags/types, and LLD diagnostic messages.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, negative diagnostic checking.
- Notable sections/directives: `.foo`, `.bar`.
- Relocation or modifier cues: `@progbits`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64 %s -o %t.o`; `not ld.lld -shared %t.o -o /dev/null 2>&1 | FileCheck %s --implicit-check-not=error:`.
- Validation uses `FileCheck`, `expected-failure harness`.
- Expected outcomes include expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `FileCheck`

## Integration Points
- Exercises the input-file reader, archive resolution, target selection, section validation, and lit diagnostics.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Weak compatibility checks can combine objects with incompatible ABI assumptions; overly strict checks can reject valid mixed inputs.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 2 RUN line(s), 6 CHECK-related line(s), and 24 total source lines.
- Primary validation tools: `FileCheck`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
