# Research: sources/linux/drivers/char/hw_random/mpfs-rng.c

## Purpose
Implements a PolarFire SoC hwrng backend that fetches entropy through the Microchip system-controller mailbox interface rather than direct MMIO.

## Important APIs/data structures
- `struct mpfs_rng { sys_controller, rng }`.
- Mailbox command constants `CMD_OPCODE`, `RNG_RESP_BYTES`, offsets, and empty payload configuration.
- Read callback `mpfs_rng_read()`.

## Control flow
- Probe acquires the system-controller handle, fills in the hwrng callback/name, registers it, and logs success.
- Each read prepares a mailbox message plus response buffer, then repeatedly issues `mpfs_blocking_transaction()` until the caller buffer is full or one response has been copied for nonblocking callers.
- Each transaction returns up to 32 bytes of entropy which are copied into the caller buffer.

## Dependencies
- `soc/microchip/mpfs.h` system-controller mailbox API and `devm_hwrng_register()`.

## Integration points
- Entropy generation is delegated to firmware/system-controller services, not a memory-mapped RNG block.
- The driver is effectively a thin adapter between the mailbox API and `rng-core`.

## Risks
- Throughput and latency depend entirely on mailbox transaction cost.
- The read path performs pointer arithmetic on `void *buf`, relying on kernel compiler behavior.

## Test/build signals
- Probe logs successful registration or system-controller acquisition failures.
- Validation is successful mailbox transactions returning full 32-byte responses and scaling across larger reads.
