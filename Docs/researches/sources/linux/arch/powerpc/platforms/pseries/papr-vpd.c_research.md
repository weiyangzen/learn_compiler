# Research: sources/linux/arch/powerpc/platforms/pseries/papr-vpd.c

## Purpose
This file exposes PAPR Vital Product Data retrieval through `/dev/papr-vpd`. Rather than streaming RTAS directly to readers, it snapshots the full VPD blob for a location code into an fd-backed in-kernel object and then lets user space read that stable blob.

## Important APIs/Data Structures
- `struct rtas_ibm_get_vpd_params`: sequence state for `ibm,get-vpd`, including location code, work area, sequence token, byte count, and last status.
- `rtas_ibm_get_vpd()`: single-step RTAS invocation with retry handling and errno mapping.
- `struct papr_rtas_sequence`: generic sequence interface filled with `vpd_sequence_begin()`, `vpd_sequence_fill_work_area()`, and `vpd_sequence_end()`.
- `papr_vpd_create_handle()`: ioctl handler that validates a user location code and builds the blob-backed file descriptor.

## Control Flow
`papr_vpd_init()` registers `/dev/papr-vpd` if `RTAS_FN_IBM_GET_VPD` is implemented. User space issues `PAPR_VPD_IOC_CREATE_HANDLE`, which copies and validates the location code, constructs a `papr_rtas_sequence`, and hands it to `papr_rtas_setup_file_interface()`. The sequence begin hook serializes all VPD retrieval with `rtas_ibm_get_vpd_lock`, allocates a 4 KiB RTAS work area, and initializes sequence number 1. The work hook repeatedly calls `rtas_ibm_get_vpd()` until the generic sequence helper decides the stream is complete, and the end hook frees the work area and releases the global mutex.

## Dependencies
This code depends on RTAS call plumbing, the shared RTAS work-area allocator, and the local `papr-rtas-common` helpers that implement blob-backed handle files. It also relies on PAPR VPD structs from both asm and uapi headers.

## Integration Points
The main integration point is user space through the misc device and returned anonymous-handle file descriptors. Internally, it shares the generic RTAS sequencing infrastructure with other pseries RTAS blob producers and uses the global VPD lock to protect firmware sequence semantics.

## Risks
The whole design assumes only one firmware VPD sequence can be in flight, so performance is intentionally serialized. If firmware changes the VPD mid-read, the code treats `RTAS_SEQ_START_OVER` as retryable and logs that condition, but repeated churn can still starve readers. The static RMA-backed location-code buffer is safe only because it is covered by the mutex.

## Test/Build Signals
The pseries-only initcall is the main build/registration signal. Runtime visibility comes from rate-limited logs on restart and unexpected RTAS statuses. There are no selftests in the file; practical validation is successful handle creation, read/seek/release on the returned file descriptor, and correct sequencing on real firmware.
