# Research: sources/llvm-project/lld/test/ELF/gnu-hash-table.s
## Purpose
This file validates emission and placement of the ELF `.gnu.hash` dynamic symbol lookup table.

## Important APIs/Data Structures
- The test data centers on `.gnu.hash`, `.dynsym`, `.dynstr`, symbol binding/visibility, bucket and chain words, and dynamic tags exposed by `llvm-readobj`.
- Target coverage in this file is i386, x86-64, powerpc64le-unknown-linux, powerpc64-unknown-linux.
- Specific exercised features: GNU hash table emission, shared object linking, ELF metadata inspection, archive extraction behavior.
- Notable sections/directives: `.data`.
- Notable symbols/labels: `bar`, `foo`, `xyz`, `zed`.

## Control Flow
- The lit flow assembles one or more objects with `llvm-mc`, then packages archive inputs with `llvm-ar`, then links them with `ld.lld` under the tested options.
- Representative commands: `echo ".globl foo; .data; .dc.a foo" > %te.s`; `llvm-mc -filetype=obj -triple=i386-pc-linux      %te.s -o %te-i386.o`; `llvm-mc -filetype=obj -triple=i386-pc-linux      %s    -o %t-i386.o`; `llvm-mc -filetype=obj -triple=x86_64-pc-linux    %s    -o %t-x86_64.o`; `... (36 more RUN lines)`.
- Validation uses `FileCheck`, `llvm-readobj`.

## Dependencies
- requires `x86,ppc`
- target triples `i386-pc-linux`, `x86_64-pc-linux`, `powerpc64le-unknown-linux`, `powerpc64-unknown-linux`
- tools `llvm-mc`, `ld.lld`, `llvm-readobj`, `llvm-ar`, `FileCheck`

## Integration Points
- Integrates symbol table finalization with dynamic section layout, hash-style options, program-header permissions, and `llvm-readobj`/`llvm-objdump` inspection.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- GNU hash correctness depends on dynamic-symbol ordering and bloom/bucket calculations; changes in symbol export, copy relocations, or segment flags can silently produce loader-incompatible hash tables.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 40 RUN line(s), 0 CHECK-related line(s), and 256 total source lines.
- Primary validation tools: `FileCheck`, `llvm-readobj`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86,ppc`.
