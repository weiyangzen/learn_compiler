# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-signing-oracles.s

## Purpose
This assembly test covers BOLT's AArch64 ptrauth signing-oracle scanner. It distinguishes safe signing of known/trusted addresses from signing of unauthenticated, unchecked, clobbered, or attacker-controlled pointers.

## Important APIs and Data Structures
Important symbols include `sym`, `callee`, and many `good_sign_*` and `bad_sign_*` functions. The data structures are encoded in register-state transitions: safe-to-dereference, trusted, checked, authenticated, clobbered, and escaped values around `pac*`, `aut*`, `ldr`, `brk`, `bl`, and subregister writes.

## Control Flow
The test compiles with `-march=armv8.3-a+pauth-lr`, runs the sign-oracle scanner with and without `--auth-traps-on-failure`, and uses FileCheck to verify which `pacda`/`pacdb`/related instructions are reported. Cases walk through address materialization, dummy loads, high-bit checks, authentication/check ordering, and clobber points.

## Dependencies
It depends on AArch64 ptrauth instruction support, BOLT source and destination safety dataflow, FileCheck, and linker behavior stable enough for the labels and function ranges used by diagnostics.

## Integration Points
This is a deep integration point for ptrauth oracle analysis. It overlaps with other address-check tests but intentionally focuses on shortest per-instruction and per-basic-block checkers.

## Risks
The risk is high sensitivity to scanner analysis rules: tightening or relaxing the trusted-state lattice changes many expected reports. Disassembler mnemonic changes or warning wording changes can also break checks.

## Test/Build Signals
Signals are successful binary-analysis runs and FileCheck expectations under `CHECK`, `NOFPAC`, and `FPAC`, especially that FPAC suppresses some unchecked-authentication reports while common unsafe signing remains diagnosed.
