# Research: sources/llvm-project/lld/test/ELF/gnustack.s
## Purpose
This file validates `.note.GNU-stack` input handling and resulting executable-stack program-header policy. Source comments emphasize: RW:      Type: PT_GNU_STACK RW-NEXT: Offset: 0x0 RW-NEXT: VirtualAddress: 0x0

## Important APIs/Data Structures
- The important structures are `.note.GNU-stack`, section flags, `PT_GNU_STACK`, and command-line options or diagnostics affecting stack permissions.
- Target coverage in this file is x86-64.
- Specific exercised features: warning escalation, negative diagnostic checking, ELF metadata inspection, multi-input lit fixture generation, GNU-stack note handling.
- Notable sections/directives: `.note.GNU-stack`.
- Notable symbols/labels: `_start`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `rm -rf %t && split-file %s %t && cd %t`; `llvm-mc -filetype=obj -triple=x86_64 a.s -o a.o`; `llvm-mc -filetype=obj -triple=x86_64 x.s -o x.o`; `llvm-mc -filetype=obj -triple=x86_64 nox.s -o nox.o`; `... (12 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `expected-failure harness`.
- Expected outcomes include check prefixes: RWX, RW, NOGNUSTACK, ERR; expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `split-file`, `FileCheck`

## Integration Points
- Integrates input-section flag scanning with program-header synthesis and warning/error behavior observed through readobj/FileCheck.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Incorrect stack permission propagation is security-sensitive and can also break legacy objects that intentionally request an executable stack.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 16 RUN line(s), 0 CHECK-related line(s), and 61 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
