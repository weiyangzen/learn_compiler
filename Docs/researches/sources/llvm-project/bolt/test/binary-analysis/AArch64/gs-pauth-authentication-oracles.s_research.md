# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-authentication-oracles.s

## Purpose

`sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-authentication-oracles.s` checks AArch64 authentication-oracle detection for authenticated pointers used in returns, calls, branches, loads, stores, leaks, unchecked paths, and FPAC trap modes. It is a AArch64 binary-analysis assembly test with 791 source line(s).

## Important APIs/Data Structures

- Entry/global symbols: `callee`, `good_ret`, `good_call`, `good_branch`, `good_load_other_reg`, `good_load_same_reg`, `good_explicit_check`, `bad_unchecked`, and 45 more.
- Local labels and CFG anchors: `sym`, `callee`, `good_ret`, `good_call`, `good_branch`, `good_load_other_reg`, `good_load_same_reg`, `good_explicit_check`, and 46 more.
- Special sections/tables: none declared directly.
- Lit/BOLT options: `--auth-traps-on-failure`, `--scanners=ptrauth-auth-oracles`.

## Control Flow

The lit flow compiles the AArch64 assembly fixture, usually with pointer-authentication architecture flags, then runs `llvm-bolt-binary-analysis` with scanner options such as `--auth-traps-on-failure`, `--scanners=ptrauth-auth-oracles`. The assembly labels define small positive and negative dataflow examples; FileCheck assertions match scanner findings, safe functions, and diagnostic detail. The source contains 3 RUN directive(s) and 128 CHECK assertion(s).

## Dependencies

LLVM lit, FileCheck, clang targeting AArch64 with pointer-authentication architecture flags, and llvm-bolt-binary-analysis. Tools observed in RUN lines: `clang`, `llvm-bolt-binary-analysis`, `FileCheck`.

## Integration Points

Integrates with BOLT binary-analysis scanner coverage. The labels are intentionally named to make scanner output deterministic, and the checks tie assembly dataflow cases to emitted security diagnostics.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures; small instruction scheduling or register-dataflow changes may change scanner findings.

## Test/Build Signals

Primary signals are successful execution of 3 RUN directive(s) and FileCheck matches such as:
- `good_ret`
- `good_call`
- `good_branch`
- `good_load_other_reg`
