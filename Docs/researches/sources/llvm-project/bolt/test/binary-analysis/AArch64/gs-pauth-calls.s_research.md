# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-calls.s

## Purpose
This AArch64 assembly lit test is a broad regression suite for BOLT's pointer-authenticated forward-control-flow scanner. It distinguishes protected and unprotected direct calls, indirect calls, branch-register calls, veneers, PLT-style transfers, and unreachable code handling.

## Important APIs and Data Structures
The important symbols are many small functions named with `good_` and `bad_` prefixes, plus `callee` and `main`. The assembly uses PAC/AUT instructions such as `paciasp`, `autiasp`, `autia`, `autib`, `blraa`, `blrab`, `braa`, `brab`, ordinary `bl`/`blr`/`br`, and FileCheck prefixes that encode the expected gadget reports.

## Control Flow
The test compiles with `-march=armv8.3-a`, runs `llvm-bolt-binary-analysis --scanners=ptrauth-forward-cf` with and without `--auth-traps-on-failure`, and checks stderr. Each function sets up a small authentication scenario, executes a call or branch, and expects either no report for a protected transfer or a precise `GS-PAUTH` warning for an unsafe one.

## Dependencies
It depends on clang, AArch64 code generation with pointer authentication instructions, `llvm-bolt-binary-analysis`, and FileCheck. It also depends on BOLT's CFG construction being precise enough to classify unreachable basic blocks separately from analyzed code.

## Integration Points
The file integrates with the `bolt/test/binary-analysis/AArch64` suite and directly exercises the ptrauth forward-CF scanner used by BOLT binary-analysis tooling.

## Risks
This test is sensitive to instruction spelling, disassembly formatting, and scanner warning text. CFG precision changes can alter whether an unsafe transfer is analyzed, especially in unreachable-block cases.

## Test/Build Signals
Build/test signals are successful clang assembly/link, successful binary-analysis runs, and FileCheck matches for protected calls being absent and unsafe call diagnostics being present. The final `main` only makes the binary linkable; the behavioral signal is scanner output.
