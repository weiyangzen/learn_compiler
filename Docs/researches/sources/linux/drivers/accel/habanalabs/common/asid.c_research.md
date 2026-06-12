# Research: sources/linux/drivers/accel/habanalabs/common/asid.c

## Purpose
- Implements simple ASID bitmap allocation and release for HabanaLabs device contexts.

## Important APIs/Data Structures
- Lifecycle: `hl_asid_init()`, `hl_asid_fini()`.
- Allocation helpers: `hl_asid_alloc()`, `hl_asid_free()`.
- State fields used on `struct hl_device`: `asid_bitmap`, `asid_mutex`, and `asic_prop.max_asid`.

## Control Flow
- Initialization allocates a zeroed bitmap sized to `max_asid`, initializes the mutex, and reserves ASID 0 for the kernel driver and device CPU.
- Allocation locks the mutex, finds the first zero bit, marks it allocated, and returns 0 if the bitmap is exhausted.
- Free validates that the ASID is neither the kernel-reserved slot nor out of range before clearing the bit.

## Dependencies
- Depends on the common Habana device header `habanalabs.h` and Linux bitmap or mutex primitives.

## Integration Points
- Supplies low-level ASID bookkeeping for higher-level context-management code elsewhere in the Habana common driver.

## Risks
- Returning 0 on exhaustion overlaps with the reserved ASID value, so callers must treat 0 as failure rather than a valid allocation.
- Validation on free only logs critical errors; it does not guard with the mutex, so callers are expected to serialize correctly.

## Test/Build Signals
- Build signals: clean compilation against bitmap allocation helpers.
- Runtime signals: stable context-ASID allocation under load and no accidental reuse of the reserved kernel ASID.
