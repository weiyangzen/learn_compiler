# Research: sources/llvm-project/lld/test/ELF/image-base.s
## Purpose
This file checks image base selection and its effect on linked ELF virtual addresses. Source comments emphasize: ERR: error: --image-base: number expected, but got ABC WARN: warning: --image-base: address isn't multiple of page size: 0x1000

## Important APIs/Data Structures
- Uses `--image-base`, section virtual addresses, program headers, and symbol values as observed by objdump/readobj.
- Target coverage in this file is x86-64.
- Specific exercised features: image base address handling, negative diagnostic checking, ELF metadata inspection.
- Notable symbols/labels: `_start`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; `ld.lld --image-base=0x1000000 %t -o %t1`; `llvm-readobj -l %t1 | FileCheck %s`; `not ld.lld --image-base=ABC %t -o /dev/null 2>&1 | FileCheck --check-prefix=ERR %s`; `... (3 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`, `expected-failure harness`.
- Expected outcomes include check prefixes: ERR, WARN; expected diagnostics are part of the contract.

## Dependencies
- requires `x86`
- target triples `x86_64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Ties driver options to output-section address assignment and program-header construction.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Incorrect image-base arithmetic shifts every absolute address and can break loaders, scripts, or position-dependent code.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 7 RUN line(s), 51 CHECK-related line(s), and 70 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `x86`.
