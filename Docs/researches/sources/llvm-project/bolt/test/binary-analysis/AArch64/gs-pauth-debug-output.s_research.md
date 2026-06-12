# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-debug-output.s

## Purpose
This test locks down debug output from the AArch64 pointer-authentication gadget scanners so developers can inspect meaningful dataflow state, CFG layout, CFI handling, and scanner decisions.

## Important APIs and Data Structures
Key functions are `simple`, `clobber`, `nocfg`, `auth_oracle`, `cfi_inst_df`, `cfi_inst_nocfg`, and `main`. The checks reference BOLT debug structures such as Binary Function dumps, basic-block layout, source/destination safety states, trusted register sets, and CFI instruction printing.

## Control Flow
The file compiles a small AArch64 binary, then runs `llvm-bolt-binary-analysis` under `-debug-only bolt-pauth-scanner` for PAC-ret and all-ptrauth scanners, with and without FPAC trap assumptions. FileCheck validates the order and shape of debug traces for register-safety propagation and oracle reporting.

## Dependencies
It depends on an asserts-enabled LLVM build because `-debug-only` is only available there. It also depends on AArch64 pointer-authentication assembly, BOLT disassembly/CFG construction, and FileCheck multi-prefix matching.

## Integration Points
The test integrates with scanner developer diagnostics rather than end-user warnings. It documents expected internals for the ptrauth scanner and guards CFI debug printing from regressions.

## Risks
Because it checks verbose debug text, benign refactors to dump formatting, basic-block numbering, or analysis state names can break it. It also assumes deterministic no-thread scanner execution.

## Test/Build Signals
Signals include the `REQUIRES: asserts` feature, successful compilation with `-march=armv8.3-a`, and FileCheck validation under `CHECK`, `NOFPAC`, `FPAC`, `AUTH-ORACLES`, and `PAUTH` prefixes.
