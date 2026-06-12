# Research: sources/linux/tools/testing/selftests/tpm2/tpm2_tests.py

## Purpose
This Python unittest module defines TPM2 functional tests for raw TPM access, resource-manager spaces, and nonblocking command handling.

## Important APIs and Data Structures
Test classes are `SmokeTest`, `SpaceTest`, and `AsyncTest`. Smoke tests use `tpm2.Client`, root key handles, seal/unseal blobs, PCR policies, wrong-auth/policy errors, malformed command sizes, partial reads, and busy writes. Space tests create multiple `Client.FLAG_SPACE` clients and inspect handle isolation. Async tests use `Client.FLAG_NONBLOCK` and invalid-handle flushing.

## Control Flow
`SmokeTest.setUp()` creates a root key and `tearDown()` flushes it. Individual tests build TPM state, call helper methods, catch `ProtocolError`, and assert expected response codes or data equality. Space and async tests create clients inside each test and assert isolated handles or expected errno.

## Dependencies
It depends on `unittest`, `logging`, `struct`, local `tpm2.py`, TPM2 hardware/resource-manager devices, and PCR banks that include requested PCR masks.

## Integration Points
The shell wrappers select individual classes with `python3 -m unittest -v`. The tests exercise the public API of `tpm2.py` and the kernel TPM character-device behavior.

## Risks
PCR extension tests mutate PCR state and can affect later policy expectations. Some clients are not explicitly closed in `SpaceTest`. Assertions depend on specific TPM response codes and resource-manager layering. Partial-read tests swallow exceptions but still assert variables set in the try block.

## Test/Build Signals
Success is verbose unittest `OK`. Expected negative cases include `TPM2_RC_AUTH_FAIL`, `TPM2_RC_POLICY_FAIL`, `TPM2_RC_SIZE`, command-code errors with resource-manager layer bits, and `EINVAL` for invalid async flush.
