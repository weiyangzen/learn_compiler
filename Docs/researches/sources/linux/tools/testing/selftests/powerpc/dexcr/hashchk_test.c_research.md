# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/hashchk_test.c

## Purpose
Tests non-privileged hash instruction enablement and hash key behavior for HASHST/HASHCHK under DEXCR control.

## Important APIs/Data Structures
Defines `require_nphie`, signal handler state, `hashchk_detected_test`, hash value buffer helpers, exec/fork/clone key-sharing tests, and `main` harness registration.

## Control Flow
The tests enable or require NPHIE support, deliberately trigger bad HASHCHK signals, collect hash values, and verify key randomization or sharing across exec, fork, and clone scenarios.

## Dependencies
Depends on `dexcr.h` helpers, raw hash instructions, signal/setjmp, mmap/clone/fork/exec, scheduler headers, and `utils.h`.

## Integration Points
Complements DEXCR prctl tests by exercising the actual instruction behavior controlled by the NPHIE aspect.

## Risks
Hardware support is optional. Signal classification and hash-key expectations are subtle across process creation modes, and clone stack setup must be correct.

## Test/Build Signals
Harness pass indicates expected signal and key-sharing behavior. Skips are expected on systems without DEXCR/NPHIE/hash instruction support.
