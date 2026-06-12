# Research: sources/llvm-project/lld/test/ELF/incompatible-ar-first.s
## Purpose
This file validates diagnostics for incompatible ELF inputs, including archive members, machine types, section flags, or section types. Source comments emphasize: We used to crash when * The first object seen by the symbol table is from an archive. * -m was not used.

## Important APIs/Data Structures
- The relevant structures are ELF file headers, archive member metadata, section headers, section flags/types, and LLD diagnostic messages.
- Target coverage in this file is x86-64, i386.
- Specific exercised features: negative diagnostic checking, archive extraction behavior.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/archive.s -o %ta.o`; `rm -f %t.a`; `llvm-ar rc %t.a %ta.o`; `llvm-mc -filetype=obj -triple=i686-linux %s -o %tb.o`; `... (2 more RUN lines)`.
- Validation uses `FileCheck`, `expected-failure harness`.
- Expected outcomes include expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`, `i686-linux`
- external/input fixtures `archive.s`
- tools `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`

## Integration Points
- Exercises the input-file reader, archive resolution, target selection, section validation, and lit diagnostics.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Weak compatibility checks can combine objects with incompatible ABI assumptions; overly strict checks can reject valid mixed inputs.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 6 RUN line(s), 1 CHECK-related line(s), and 14 total source lines.
- Primary validation tools: `FileCheck`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
