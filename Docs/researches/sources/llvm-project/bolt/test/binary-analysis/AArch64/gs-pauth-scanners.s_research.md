# Research: sources/llvm-project/bolt/test/binary-analysis/AArch64/gs-pauth-scanners.s

## Purpose
This file verifies BOLT's ptrauth scanner-selection semantics. It confirms that individual scanner names, comma-separated scanner lists, `ptrauth-all`, `all`, omitted `--scanners`, and FPAC mode enable the expected subsets of reports.

## Important APIs and Data Structures
The functions are intentionally named after scanner outcomes: `bad_pacret`, `bad_tail_call_common`, `bad_tail_call_nofpac`, `bad_call`, `bad_signing_oracle_common`, `bad_signing_oracle_nofpac`, and `bad_auth_oracle`. FileCheck prefixes map directly to scanner families.

## Control Flow
The test builds one AArch64 binary and invokes `llvm-bolt-binary-analysis` many times with different `--scanners` arguments. Each invocation uses `--implicit-check-not='found in function'` so only the selected scanner family can emit diagnostics.

## Dependencies
It depends on clang with `-march=armv8.3-a`, `llvm-bolt-binary-analysis`, FileCheck, and the scanner registry accepting the named scanner options.

## Integration Points
It integrates with binary-analysis option parsing and scanner composition, not just ptrauth analysis itself. It is a compatibility test for command-line behavior.

## Risks
The main risk is false failure after renaming scanner options, changing default scanner sets, or changing diagnostic text. FPAC-mode behavior is deliberately different for auth-oracle and no-FPAC cases.

## Test/Build Signals
Test signals are FileCheck matches for expected `GS-PAUTH` diagnostics under scanner-specific prefixes and the absence of diagnostics in `NO-REPORTS` FPAC auth-oracle mode.
