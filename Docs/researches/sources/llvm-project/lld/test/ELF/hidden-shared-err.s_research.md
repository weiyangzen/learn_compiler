# Research: sources/llvm-project/lld/test/ELF/hidden-shared-err.s
## Purpose
This file checks symbol visibility rules for hidden/protected definitions in shared and executable links.

## Important APIs/Data Structures
- The relevant data structures are symbol visibility bits, dynamic symbol table entries, relocation records, and diagnostics for non-exportable references.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, negative diagnostic checking.
- Notable symbols/labels: `_start`, `foo`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/hidden-shared-err.s -o %t2.o`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux %p/Inputs/hidden-shared-err2.s -o %t3.o`; `ld.lld -shared -o %t2.so %t2.o`; `... (4 more RUN lines)`.
- Validation uses `FileCheck`, `expected-failure harness`.
- Expected outcomes include expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- external/input fixtures `hidden-shared-err.s`, `hidden-shared-err2.s`
- tools `llvm-mc`, `ld.lld`, `FileCheck`

## Integration Points
- Connects ELF symbol resolution, shared-library mode, dynamic symbol emission, relocation checks, and FileCheck diagnostics.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Visibility mistakes can expose private ABI, create invalid dynamic relocations against hidden symbols, or fail to diagnose references that cannot be satisfied by a shared object.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 8 RUN line(s), 1 CHECK-related line(s), and 19 total source lines.
- Primary validation tools: `FileCheck`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
