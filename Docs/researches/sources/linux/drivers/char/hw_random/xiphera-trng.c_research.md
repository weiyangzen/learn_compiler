# Research: sources/linux/drivers/char/hw_random/xiphera-trng.c

## Purpose
Implements support for the Xiphera FPGA-based TRNG IP. The driver performs a startup/reset/zeroize handshake, validates built-in startup tests, and then exposes 32-bit random words via hwrng reads.

## Important APIs/Data Structures
- `struct xiphera_trng`: MMIO base and embedded `struct hwrng`.
- `xiphera_trng_read()`: loops while status reports `TRNG_NEW_RAND_AVAILABLE`, reads one 32-bit word, acknowledges it with `HOST_TO_TRNG_READ`, then re-enables generation.
- `xiphera_trng_probe()`: performs reset, release, enable, zeroize, startup verification, and registration.

## Control Flow
- Probe maps MMIO, issues reset, waits briefly, verifies `TRNG_ACK_RESET`, releases reset, enables and zeroizes the core, waits 20 ms, then checks for `TRNG_SUCCESSFUL_STARTUP`.
- If startup succeeds, it acknowledges zeroization, fills the hwrng fields, sets quality `900`, and registers the device.
- Read returns as many complete 32-bit words as are immediately available; it does not block or poll.

## Dependencies
- Platform bus, OF compatible `xiphera,xip8001b-trng`, MMIO helpers, sleep/delay helpers, hwrng core.

## Integration Points
- Platform driver `xiphera-trng`.
- Depends on hardware-defined command/status protocol rather than standard ready bits.

## Risks
- Startup timing is hard-coded with short sleeps; marginal hardware could fail handshake intermittently.
- Read path ignores the `wait` flag and returns partial/empty results immediately.
- Error diagnostics distinguish reset failure and startup self-test failure but not other unexpected statuses.

## Test/Build Signals
- Successful probe requires observing `TRNG_ACK_RESET` and `TRNG_SUCCESSFUL_STARTUP`.
- Failures emit explicit logs such as `failed to reset the trng ip` or `trng ip startup-tests failed`.
