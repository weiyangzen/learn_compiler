# Research: sources/linux/tools/testing/selftests/tpm2/test_smoke.sh

## Purpose
This shell wrapper runs core TPM2 smoke tests only when `/dev/tpm0` exists and reports TPM major version 2.

## Important APIs and Data Structures
It reads `/sys/class/tpm/tpm0/tpm_version_major`, uses `ksft_skip=4`, and invokes `python3 -m unittest -v tpm2_tests.SmokeTest`.

## Control Flow
The script checks the raw TPM device, verifies TPM 2.0, then delegates to the Python unittest class that exercises seal/unseal, PCR policy, malformed commands, and partial response handling.

## Dependencies
It depends on sysfs TPM metadata, `/dev/tpm0`, Python 3, and the local TPM2 Python modules.

## Integration Points
It is a kselftest entry listed by the TPM2 Makefile and selects the `SmokeTest` subset from `tpm2_tests.py`.

## Risks
A TPM 1.x device, missing sysfs version file, permission problem, or absent hardware causes skip/failure before Python coverage. It assumes the current working directory contains the Python modules.

## Test/Build Signals
Exit 4 skips unavailable or non-TPM2 systems. Verbose unittest output and process status provide pass/fail signals.
