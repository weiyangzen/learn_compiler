# Research: sources/llvm-project/lld/test/ELF/gnu-hash-table-rwsegment.s
## Purpose
This file validates emission and placement of the ELF `.gnu.hash` dynamic symbol lookup table.

## Important APIs/Data Structures
- The test data centers on `.gnu.hash`, `.dynsym`, `.dynstr`, symbol binding/visibility, bucket and chain words, and dynamic tags exposed by `llvm-readobj`.
- Target coverage in this file is x86-64.
- Specific exercised features: shared object linking, legacy segment layout, ELF metadata inspection.
- Notable symbols/labels: `bar`, `foo`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o`; `ld.lld -shared -hash-style=gnu --no-rosegment -o %t.so %t.o`; `llvm-readobj --gnu-hash-table %t.so | FileCheck %s`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86`
- target triples `x86_64-pc-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`

## Integration Points
- Integrates symbol table finalization with dynamic section layout, hash-style options, program-header permissions, and `llvm-readobj`/`llvm-objdump` inspection.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- GNU hash correctness depends on dynamic-symbol ordering and bloom/bucket calculations; changes in symbol export, copy relocations, or segment flags can silently produce loader-incompatible hash tables.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 3 RUN line(s), 9 CHECK-related line(s), and 20 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
