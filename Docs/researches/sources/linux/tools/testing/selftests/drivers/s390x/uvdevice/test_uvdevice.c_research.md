# Research: sources/linux/tools/testing/selftests/drivers/s390x/uvdevice/test_uvdevice.c

## Purpose
Validates error handling for the s390 Ultravisor `/dev/uv` attestation ioctl UAPI.

## Important APIs/Data Structures
`UVIO_IOCTL_ATT`, `struct uvio_ioctl_cb`, `struct uvio_attest`, `mmap(PROT_NONE)`, errno checks for `EFAULT`, `EINVAL`, and `ENOTTY`, and kselftest fixtures/variants.

## Control Flow
A generic fixture opens `/dev/uv`, points the ioctl control block at a buffer, and creates an inaccessible fault page. Tests pass null and faulting ioctl arguments, invalid nested argument addresses, bad argument lengths, bad flags/reserved bytes, and malformed ioctl command encodings. A second attestation fixture fills ARCB, measurement, and additional-data buffers, then checks invalid sizes, reserved fields, and faulting addresses for each attestation buffer.

## Dependencies
Requires s390 UV UAPI support, `/dev/uv` access, `asm/uvdevice.h`, anonymous mmap, and kselftest harness.

## Integration Points
Directly targets the s390 Ultravisor UAPI driver and skips from `main` if `/dev/uv` cannot be opened.

## Risks
Tests focus on rejection paths, not successful attestation. Open uses `O_ACCMODE`, which is zero and effectively read-only; behavior depends on the device accepting that mode.

## Test/Build Signals
Harness tests run after `main` confirms `/dev/uv`; missing device exits with `ksft_exit_skip`.
