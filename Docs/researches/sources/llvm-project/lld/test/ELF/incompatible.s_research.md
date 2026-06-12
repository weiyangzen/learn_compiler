# Research: sources/llvm-project/lld/test/ELF/incompatible.s
## Purpose
This file validates diagnostics for incompatible ELF inputs, including archive members, machine types, section flags, or section types. Source comments emphasize: A-AND-B: error: {{.*}}b.o is incompatible with {{.*}}a.o B-AND-C: warning: {{.*}}c.o is incompatible with {{.*}}b.o A-AND-SO: i686.so is incompatible with {{.*}}a.o

## Important APIs/Data Structures
- The relevant structures are ELF file headers, archive member metadata, section headers, section flags/types, and LLD diagnostic messages.
- Target coverage in this file is x86-64, i386, AArch64.
- Specific exercised features: shared object linking, negative diagnostic checking, archive extraction behavior.
- Notable sections/directives: `.data`.
- Notable symbols/labels: `_start`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %ta.o`; `llvm-mc -filetype=obj -triple=i686-unknown-linux %s -o %tb.o`; `ld.lld -shared %tb.o -o %ti686.so`; `llvm-mc -filetype=obj -triple=aarch64-unknown-linux %s -o %tc.o`; `... (37 more RUN lines)`.
- Validation uses `FileCheck`, `expected-failure harness`.
- Expected outcomes include check prefixes: A-AND-B, B-AND-C, A-AND-SO, C-AND-SO, SO-AND-C, A-ONLY, B-ONLY, C-ONLY, C-AND-SO-I386, SO-AND-C-I386; expected diagnostics are part of the contract.

## Dependencies
- requires `x86,aarch64`
- target triples `x86_64-unknown-linux`, `i686-unknown-linux`, `aarch64-unknown-linux`, `x86_64-pc-linux`, `i686-linux`
- external/input fixtures `archive2.s`
- tools `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`

## Integration Points
- Exercises the input-file reader, archive resolution, target selection, section validation, and lit diagnostics.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Weak compatibility checks can combine objects with incompatible ABI assumptions; overly strict checks can reject valid mixed inputs.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 41 RUN line(s), 0 CHECK-related line(s), and 78 total source lines.
- Primary validation tools: `FileCheck`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86,aarch64`.
