# Research: sources/llvm-project/lld/test/ELF/gnu-property-err.s
## Purpose
This file checks parsing, alignment, and diagnostics for `.note.gnu.property` notes. Source comments emphasize: ERR1: error: {{.*}}.o:(.note.gnu.property+0x0): data is too short ERR2: error: {{.*}}.o:(.note.gnu.property+0x10): program property is too short ERR3: error: {{.*}}.o:(.note.gnu.property+0x10): FEATURE_1_AND entry is too short

## Important APIs/Data Structures
- The data structures are ELF note headers, property type/size fields, alignment padding, program properties, and the `PT_GNU_PROPERTY` program header when emitted.
- Target coverage in this file is AArch64.
- Specific exercised features: negative diagnostic checking, multi-input lit fixture generation.
- Notable sections/directives: `".note.gnu.property"`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `split-file %s %t`; `llvm-mc -filetype=obj -triple=aarch64 %t/1.s -o %t1.o`; `not ld.lld %t1.o -o /dev/null 2>&1 | FileCheck %s --check-prefix=ERR1`; `llvm-mc -filetype=obj -triple=aarch64 %t/2.s -o %t2.o`; `... (7 more RUN lines)`.
- Validation uses `FileCheck`, `expected-failure harness`.
- Expected outcomes include check prefixes: ERR1, ERR2, ERR3; expected diagnostics are part of the contract.

## Dependencies
- requires `aarch64`
- target triples `aarch64`, `aarch64_be`
- tools `llvm-mc`, `ld.lld`, `split-file`, `FileCheck`

## Integration Points
- Ties input note parsing to output note merging, target feature metadata, diagnostics, and readelf/readobj program-header validation.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Malformed note alignment or size accounting can make LLD accept invalid metadata, drop security properties, or emit notes the runtime cannot parse.
- Because this is a negative-path test, diagnostic wording and the choice between warning and error are part of the observable API and may need deliberate updates when behavior changes.

## Test/Build Signals
- Contains 11 RUN line(s), 0 CHECK-related line(s), and 55 total source lines.
- Primary validation tools: `FileCheck`, `expected-failure harness`.
- This test intentionally covers an error or warning path, so diagnostic text is a build signal.
- It is gated by lit requirements: `aarch64`.
