# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-address-materialization.s

## Purpose

`sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-address-materialization.s` tests pointer-auth analysis of address materialization through `adr`, `adrp`, `add`, relocation, and constant-offset patterns, distinguishing safe materialization from signing-oracle candidates. It is a AArch64 binary-analysis assembly test with 260 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `good_adr`, `good_adrp`, `good_adrp_add`, `good_adrp_add_with_const_offset`, `bad_adrp_with_nonconst_offset`, `bad_split_adrp`, `bad_immediate_constant`, `good_adr_with_add`, and 9 more.
- Local labels and CFG anchors: `sym`, `good_adr`, `good_adrp`, `good_adrp_add`, `good_adrp_add_with_const_offset`, `bad_adrp_with_nonconst_offset`, `bad_split_adrp`, `bad_immediate_constant`, and 10 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--no-relax`, `--scanners=ptrauth-all`.

## Control Flow

The lit flow compiles the AArch64 assembly fixture, usually with pointer-authentication architecture flags, then runs `llvm-bolt-binary-analysis` with scanner options such as `--no-relax`, `--scanners=ptrauth-all`. The assembly labels define small positive and negative dataflow examples; FileCheck assertions match scanner findings, safe functions, and diagnostic detail. The source contains 2 RUN directive(s) and 71 CHECK assertion(s).

## Dependencies

LLVM lit, FileCheck, clang targeting AArch64 with pointer-authentication architecture flags, and llvm-bolt-binary-analysis. Tools observed in RUN lines: `clang`, `llvm-bolt-binary-analysis`, `FileCheck`.

## Integration Points

Integrates with BOLT binary-analysis scanner coverage. The labels are intentionally named to make scanner output deterministic, and the checks tie assembly dataflow cases to emitted security diagnostics.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures; small instruction scheduling or register-dataflow changes may change scanner findings.

## Test/Build Signals

Primary signals are successful execution of 2 RUN directive(s) and FileCheck matches such as:
- `good_adr`
- `good_adrp`
- `good_adrp_add`
- `good_adrp_add_with_const_offset`
