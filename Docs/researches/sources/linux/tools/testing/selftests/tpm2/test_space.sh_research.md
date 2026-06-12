# Research: sources/linux/tools/testing/selftests/tpm2/test_space.sh

## Purpose
This shell wrapper runs TPM resource-manager space tests when `/dev/tpmrm0` is available.

## Important APIs and Data Structures
It defines `ksft_skip=4`, checks `/dev/tpmrm0`, and runs `python3 -m unittest -v tpm2_tests.SpaceTest`.

## Control Flow
Execution skips on missing TPM resource-manager node; otherwise Python unittest runs tests for independent TPM spaces, flushing, handle isolation, and invalid command code behavior.

## Dependencies
It depends on Python 3, the local TPM2 modules, and the kernel TPM resource manager device.

## Integration Points
It is the Makefile-registered kselftest entry for `SpaceTest` coverage.

## Risks
Device permissions, missing resource-manager support, or persistent TPM state can affect results. The wrapper does not check `/dev/tpm0` or TPM major version directly.

## Test/Build Signals
Skip code 4 means no `/dev/tpmrm0`; success/failure is reported by `unittest -v`.
