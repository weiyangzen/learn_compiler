# Research: sources/linux/tools/testing/selftests/tpm2/test_async.sh

## Purpose
This shell wrapper runs the TPM2 asynchronous unittest class when both the raw TPM and resource-manager TPM nodes are present.

## Important APIs and Data Structures
The script defines `ksft_skip=4`, checks `/dev/tpm0` and `/dev/tpmrm0`, and invokes `python3 -m unittest -v tpm2_tests.AsyncTest`.

## Control Flow
Execution is linear: missing either device exits with the kselftest skip code; otherwise the Python unittest runner handles discovery and result reporting for `AsyncTest`.

## Dependencies
It depends on shell, Python 3, `tpm2_tests.py`, `tpm2.py`, `/dev/tpm0`, and `/dev/tpmrm0`.

## Integration Points
It is listed in the TPM2 Makefile as a kselftest program and bridges the kselftest harness to Python unittest.

## Risks
The wrapper does not check TPM version, because async coverage includes resource-manager/nonblocking behavior. Device permissions or missing Python modules surface as unittest failures.

## Test/Build Signals
Skip exit code 4 means required TPM devices are absent. Success/failure comes from the verbose unittest output for `AsyncTest`.
