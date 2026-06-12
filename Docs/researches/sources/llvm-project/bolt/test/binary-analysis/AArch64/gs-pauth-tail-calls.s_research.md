# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-tail-calls.s

## Purpose
This file tests BOLT's AArch64 ptrauth tail-call scanner. It validates that tail calls only occur when the link register state and target authentication state are trusted according to the scanner model.

## Important APIs and Data Structures
The function set includes direct, PLT-like, and indirect tail-call variants with `good_` and `bad_` names. The assembly uses authenticated returns, LR clobbering, branch-to-target tail calls, and ptrauth branch instructions to encode scanner inputs.

## Control Flow
The lit flow compiles the assembly and runs `llvm-bolt-binary-analysis --scanners=ptrauth-tail-calls` with and without FPAC trap assumptions. FileCheck confirms that protected tail calls are silent and untrusted LR or unauthenticated target cases are reported.

## Dependencies
It depends on AArch64 ptrauth assembly, clang, BOLT binary-analysis, scanner CFG/dataflow, and FileCheck output matching.

## Integration Points
The test integrates with the binary-analysis AArch64 security scanner suite and complements the forward-CF scanner by focusing on tail-call edges and LR validity.

## Risks
Changes in BOLT's tail-call classification, PLT recognition, or LR trust propagation can change diagnostics. Some cases rely on short hand-written functions where one instruction movement could change analysis state.

## Test/Build Signals
Build signals are normal clang/link success. Test signals are matching `GS-PAUTH` warnings for unsafe tail calls and no matches for `good_` functions.
