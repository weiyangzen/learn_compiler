# Research: sources/linux/drivers/crypto/talitos.h

## Purpose
Defines the Talitos SEC descriptor formats, per-device/per-channel software state, feature flags, and the large register/macro vocabulary that `talitos.c` uses to drive SEC1 and SEC2 hardware.

## Important APIs/Data Structures
- `struct talitos_ptr`: wire-format pointer/length entry with SEC1 and SEC2 layouts packed into a union.
- `struct talitos_desc`: hardware descriptor header plus seven pointer slots and an optional `next_desc` link used for SEC1 chaining.
- `struct talitos_edesc`: software-extended descriptor carrying scatterlist metadata, IV/link-table DMA addresses, the embedded hardware descriptor, and flexible trailing storage for link tables or bounce buffers.
- `struct talitos_request`: queue entry storing descriptor DMA address, completion callback, and caller context.
- `struct talitos_channel`: per-channel software FIFO, MMIO base, atomic submit counter, and separate head/tail locks.
- `struct talitos_private`: central driver state with mapped register blocks, feature bits, IRQs, channel geometry, algorithm list, tasklets, and RNG registration state.
- `has_ftr_sec1()`: inline feature helper that resolves SEC generation from build config and runtime feature flags.

## Control Flow
- There is no runtime control flow by itself, but the header encodes how callers interpret descriptors and registers.
- Callers populate `struct talitos_desc` / `struct talitos_edesc`, branch on `has_ftr_sec1()`, and choose different pointer lengths, channel reset bits, interrupt masks, and register strides.
- Probe code fills `struct talitos_private`, then request and interrupt paths repeatedly use the register offsets and bit definitions here to submit work and decode completion/error status.

## Dependencies
- Linux endian and type infrastructure for `__be16`, `__be32`, `dma_addr_t`, `atomic_t`, `spinlock_t`, `tasklet_struct`, and list/rng/platform types.
- Kconfig symbols `CONFIG_CRYPTO_DEV_TALITOS1` and `CONFIG_CRYPTO_DEV_TALITOS2` influence `has_ftr_sec1()`.
- Consumed primarily by `talitos.c`.

## Integration Points
- Serves as the contract between the Talitos driver implementation and SEC hardware register layout.
- Encodes feature bits such as `TALITOS_FTR_HW_AUTH_CHECK`, `TALITOS_FTR_SHA224_HWINIT`, and `TALITOS_FTR_SEC1` that gate algorithm exposure and workarounds in the implementation.
- Exposes enough structure for callbacks and request queues to pass around descriptors without duplicating hardware-format knowledge in the `.c` file.

## Risks
- Layout mistakes here are high impact because descriptor structs must match hardware exactly; even a small field reorder would break DMA transactions.
- SEC1/SEC2 unions and conditional length fields are easy to misuse, especially around `len` vs `len1` and the presence or absence of `j_extent`.
- Register macro errors can invert interrupt masking or reset semantics and are hard to diagnose because failures surface as device timeouts.

## Test/Build Signals
- Compile-time consumers provide good coverage: struct layout, macro names, and feature flags are referenced throughout `talitos.c`, so incompatible edits should trigger compiler failures.
- Runtime signals appear as probe failures, invalid descriptor execution, interrupt storms, or wrong crypto results when register definitions drift from hardware.
