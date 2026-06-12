# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/dexcr_test.c

## Purpose
Tests userspace DEXCR prctl controls for individual aspects and on-exec inheritance behavior.

## Important APIs/Data Structures
Uses `dexcr_prctl_onexec_test_child`, `dexcr_prctl_aspect_test`, and per-aspect wrappers for IBRTPD, SRAPD, and NPHIE. It calls `pr_get_dexcr`, `pr_set_dexcr`, `fork/exec`, and aspect metadata from `dexcr.h`.

## Control Flow
`main` probes DEXCR availability, then harness-runs each aspect test. Aspect tests check support/editability, set/clear control bits, and verify expected DEXCR/effective values before and after exec where applicable.

## Dependencies
Depends on `dexcr.c` helpers, `utils.h` harness, prctl UAPI constants, fork/exec, and readable DEXCR SPRs.

## Integration Points
Main functional test binary for the DEXCR suite, validating kernel prctl ABI against hardware-visible state.

## Risks
Some aspects may be unsupported or hypervisor-enforced, requiring careful skip/fail distinction. Exec child status parsing must match helper output expectations.

## Test/Build Signals
Pass is harness success for supported aspects or clear skips for unsupported hardware. Failures indicate prctl return errors or incorrect DEXCR bit state.
