# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-address-checks.s

## Purpose

`sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-address-checks.s` exercises AArch64 pointer-auth signing-oracle detection around address checks, XPACI/XPACD stripping, explicit traps, branches, and missing or mismatched validation patterns. It is a AArch64 binary-analysis assembly test with 664 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `raise_error`, `resign_no_check`, `resign_xpaci_good`, `resign_xpacd_good`, `resign_xpaci_wrong_error`, `resign_xpaci_missing_brk`, `resign_xpaci_missing_branch_and_brk`, `resign_xpaci_unrelated_auth_and_check`, and 36 more.
- Local labels and CFG anchors: `raise_error`, `resign_no_check`, `resign_xpaci_good`, `resign_xpacd_good`, `resign_xpaci_wrong_error`, `resign_xpaci_missing_brk`, `resign_xpaci_missing_branch_and_brk`, `resign_xpaci_unrelated_auth_and_check`, and 36 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--emit-relocs`, `--scanners=ptrauth-all`.

## Control Flow

The lit flow compiles the AArch64 assembly fixture, usually with pointer-authentication architecture flags, then runs `llvm-bolt-binary-analysis` with scanner options such as `--emit-relocs`, `--scanners=ptrauth-all`. The assembly labels define small positive and negative dataflow examples; FileCheck assertions match scanner findings, safe functions, and diagnostic detail. The source contains 2 RUN directive(s) and 104 CHECK assertion(s).

## Dependencies

LLVM lit, FileCheck, clang targeting AArch64 with pointer-authentication architecture flags, and llvm-bolt-binary-analysis. Tools observed in RUN lines: `clang`, `llvm-bolt-binary-analysis`, `FileCheck`.

## Integration Points

Integrates with BOLT binary-analysis scanner coverage. The labels are intentionally named to make scanner output deterministic, and the checks tie assembly dataflow cases to emitted security diagnostics.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures; small instruction scheduling or register-dataflow changes may change scanner findings.

## Test/Build Signals

Primary signals are successful execution of 2 RUN directive(s) and FileCheck matches such as:
- `GS-PAUTH: signing oracle found in function resign_no_check, basic block {{[^,]+}}, at address`
- `The instruction is     {{[0-9a-f]+}}:      pacia x0, x2`
- `The 0 instructions that write to the affected registers after any authentication are:`
- `resign_xpaci_good`
