# Research: sources/linux/tools/testing/selftests/arm64/pauth/pac_corruptor.S

## Purpose

`sources/linux/tools/testing/selftests/arm64/pauth/pac_corruptor.S` contains a minimal assembly helper that corrupts a PAC-protected return address so the PAC signal-path test can observe the resulting fault.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `the PAC helper functions or constants in this file`

## Control Flow

The PAC tests sign controlled values, compare signatures across keys and processes, use shared mappings for exec-boundary checks, and deliberately corrupt authenticated control flow where the testcase expects a signal.

## Dependencies

It depends on local `helper.h`, kselftest support, arm64 PAC instructions or compiler builtins, and includes the assembly entry point only.

## Integration Points

It integrates through the pauth Makefile, which builds the main `pac` test, helper object, assembly corruptor, and the `exec_target` child program.

## Risks

Risks include running on hardware without the required PAC feature, compiler or assembler support for PAC instructions, signal-code differences for corrupt return addresses, and shared-memory layout mismatches between parent and exec target.

## Test and Build Signals

Signals are kselftest pass/skip/fail results from `pac`, successful `exec_target` execution, changed or preserved PAC signatures as expected, and the expected fault path for corrupted PAC state.
