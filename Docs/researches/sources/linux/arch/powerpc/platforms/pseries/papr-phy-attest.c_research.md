# Research: sources/linux/arch/powerpc/platforms/pseries/papr-phy-attest.c

## Purpose
Implements `/dev/papr-physical-attestation`, letting userspace submit an attestation command block and receive the full multi-call RTAS response through an immutable file-backed blob.

## Important APIs/data structures
- Request/sequence state: `struct rtas_phy_attest_params`.
- RTAS helper: `rtas_physical_attestation()`.
- Sequence callbacks: `phy_attest_sequence_begin()`, `phy_attest_sequence_end()`, `phy_attest_sequence_fill_work_area()`.
- Userspace entry points: `papr_phy_attest_create_handle()`, `papr_phy_attest_dev_ioctl()`.
- Uses common file handlers from `papr-rtas-common.c`.

## Control flow
- Init checks for `RTAS_FN_IBM_PHYSICAL_ATTESTATION` and registers a misc device.
- Userspace issues `PAPR_PHY_ATTEST_IOC_HANDLE` with a `papr_phy_attest_io_block`.
- The driver copies the command block, derives `cmd_len`, builds a `papr_rtas_sequence`, and invokes `papr_rtas_setup_file_interface()`.
- Sequence begin locks `rtas_ibm_physical_attestation_lock`, allocates a 4K work area, copies the command into it, and initializes sequence counters.
- The work callback repeatedly calls `ibm,physical-attestation`, appending returned chunks until status indicates completion.
- Sequence end frees the work area, drops the mutex, and frees the parameter block.
- Reads and seek operations on the returned handle are handled by the generic blob helpers.

## Dependencies
- RTAS work-area helpers and the `ibm,physical-attestation` firmware call.
- Shared sequence/blob infrastructure from `papr-rtas-common`.
- UAPI `papr-physical-attestation.h`.

## Integration points
- Exposes a misc control device and anon-inode read handles similar to other PAPR sequence interfaces.
- Serializes all attestation sequences using the global RTAS lock for this function.

## Risks
- Entire response retrieval is completed before returning the FD, so large or slow firmware responses tie up the ioctl path.
- Correctness depends on `cmd_len` matching the embedded big-endian length field in the user-provided command block.
- Unexpected firmware statuses are collapsed to `-EIO`, which is safe but coarse for diagnosis.

## Test/build signals
- Device only appears when the RTAS function is implemented.
- Runtime warnings cover oversized firmware writes and unexpected statuses.
