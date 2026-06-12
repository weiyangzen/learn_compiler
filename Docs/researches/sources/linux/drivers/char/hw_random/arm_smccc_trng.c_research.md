# Research: sources/linux/drivers/char/hw_random/arm_smccc_trng.c

## Purpose
Bridges the Arm SMCCC TRNG firmware interface into Linux hwrng, allowing entropy retrieval from a higher exception level or hypervisor-defined firmware service.

## Important APIs/data structures
- `smccc_trng_read()`: main read loop using `arm_smccc_1_1_invoke()`.
- `copy_from_registers()`: repacks entropy words returned in `res.a3/a2/a1`.
- `MAX_BITS_PER_CALL` chooses 32-bit or 64-bit ABI width by architecture.
- `smccc_trng_probe()` allocates and registers a bare `struct hwrng`.

## Control flow
- Probe allocates a `struct hwrng`, sets name/read callback, and registers it.
- Reads repeatedly invoke `ARM_SMCCC_TRNG_RND32` or `RND64` for as many bits as each firmware call can return.
- `SMCCC_RET_SUCCESS` copies entropy into the caller buffer; `SMCCC_RET_TRNG_NO_ENTROPY` either returns early or retries with rescheduling up to `SMCCC_TRNG_MAX_TRIES`.
- Any other firmware status becomes `-EIO`.

## Dependencies
- Arm SMCCC API, platform-device instantiation of `smccc_trng`, and hwrng core registration.

## Integration points
- Entire backend is firmware-mediated; there is no direct MMIO or IRQ use.
- Registers as `"smccc_trng"` and depends on some other platform code creating the device.

## Risks
- Entropy availability and correctness are delegated entirely to firmware.
- Nonblocking callers can observe short reads whenever firmware reports `NO_ENTROPY`.
- The driver performs no separate health-test verification beyond SMCCC status codes.

## Test/build signals
- Build signal: architecture-sensitive width selection for 32-bit vs 64-bit SMCCC.
- Runtime signal is mostly success or `-EIO`; there are no explicit logs in the steady-state path.
- Practical validation is that firmware calls return data and probe succeeds.
