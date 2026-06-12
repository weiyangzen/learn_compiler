# Research: sources/linux/include/linux/pds/pds_intr.h

## Purpose
Defines the PDS interrupt-control register layout and small MMIO helper functions for coalescing, masking, credits, and interrupt rearming.

## Important APIs/Data Structures
`struct pds_core_intr` maps a 32-byte interrupt control register block. It includes coalescing initialization, mask state, signed credits, flags, mask-on-assert, and current coalescing timer. `struct pds_core_intr_status` exposes status bits. Enums define mask values and credit bit composition, including `PDS_CORE_INTR_CRED_REARM`. Inline helpers write coalescing, mask, credits, clean flags, clean, and mask-on-assert fields.

## Control Flow
Drivers configure coalescing and mask behavior with MMIO writes. On interrupt handling, they return consumed credits through `pds_core_intr_credits()` or `pds_core_intr_clean_flags()`, optionally unmasking and resetting the timer. If an invalid credit count is passed, the helper warns, rereads the signed hardware credit field, masks it, and writes that value with flags.

## Dependencies
The header depends on MMIO primitives `iowrite32()` and `ioread32()`, `WARN_ON_ONCE()`, and kernel fixed-width types.

## Integration Points
PDS queue and event paths use these helpers to control per-interrupt resources associated with AdminQ, NotifyQ, or data queues.

## Risks
Credits are documented as signed but written through a `u32` helper, so masking and range checks are critical. Incorrect coalescing conversion from microseconds to device units can cause interrupt storms or latency. Legacy interrupt mode requires correct `mask_on_assert` selection.

## Test/Build Signals
The compile-time size assertion checks the hardware register block size. Runtime tests should verify mask/unmask, credit return, coalescing reset, and invalid-credit warning behavior against device registers.
