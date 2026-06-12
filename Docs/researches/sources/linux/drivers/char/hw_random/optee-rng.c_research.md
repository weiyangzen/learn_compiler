# Research: sources/linux/drivers/char/hw_random/optee-rng.c

## Purpose
Exposes an RNG Trusted Application in OP-TEE as a Linux hwrng source. The driver opens a TEE client session, queries TA metadata such as data rate and quality, allocates shared memory for entropy transfers, and services `hwrng.read` by invoking TA commands.

## Important APIs/Data Structures
- `struct optee_rng_private`: device handle, TEE context/session, advertised rate, shared-memory pool, and `struct hwrng`.
- `get_optee_rng_data()`: performs `TEE_IOCTL_PARAM_ATTR_TYPE_MEMREF_INOUT` invocation of `TA_CMD_GET_ENTROPY`.
- `get_optee_rng_info()`: invokes `TA_CMD_GET_RNG_INFO` to populate `data_rate` and `hwrng.quality`.
- `optee_rng_init()` / `optee_rng_cleanup()`: allocate/free kernel-backed shared memory for entropy exchange.

## Control Flow
- `optee_rng_probe()` opens an OP-TEE context, opens a session to the matched TA UUID, queries rate/quality, registers the hwrng device, and stores the TEE device pointer.
- Reads cap `max` to `MAX_ENTROPY_REQ_SZ`, repeatedly fetch entropy into shared memory, copy it out, and optionally sleep based on advertised byte rate when `wait` is true.
- Remove closes the TEE session and context.

## Dependencies
- TEE subsystem (`tee_drv.h`), OP-TEE implementation matching, shared memory allocation, UUID export.
- Matched TA must implement commands `TA_CMD_GET_ENTROPY` and `TA_CMD_GET_RNG_INFO`.

## Integration Points
- Registers as a `tee_client_driver` bound by a specific UUID.
- Integrates with the hwrng framework through a single global `pvt_data` instance.

## Risks
- Uses one static global `struct optee_rng_private`, so multiple devices or concurrent probes would share state.
- TA failures are mostly flattened into zero-byte reads or `-EINVAL`, which can obscure root cause.
- `TEE_ERROR_HEALTH_TEST_FAIL` is documented but not explicitly translated into a distinct Linux error.

## Test/Build Signals
- Successful runtime requires an OP-TEE core, the specific RNG TA UUID, session open success, and shared-memory allocation.
- Probe logs failures for context/session open, info command invocation, or hwrng registration.
