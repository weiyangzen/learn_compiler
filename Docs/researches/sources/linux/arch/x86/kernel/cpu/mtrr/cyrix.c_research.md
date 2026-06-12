# Research: sources/linux/arch/x86/kernel/cpu/mtrr/cyrix.c

## Purpose
This file implements the Cyrix ARR-based legacy MTRR backend for 32-bit x86 CPUs. It reads and writes Address Range Registers through Cyrix control registers, handling the cache/TLB sequencing required around ARR changes.

## Important APIs/Data Structures
- `cyrix_get_arr()`: decodes ARR register contents into base, size, and cache type.
- `cyrix_get_free_region()`: picks an ARR slot, with special handling for large ranges and ARR7.
- `prepare_set()` / `post_set()`: bracket ARR writes with cache disable/flush and CR4/PGE handling.
- `cyrix_set_arr()`: encodes and writes one ARR.
- `const struct mtrr_ops cyrix_mtrr_ops`: backend vtable.

## Control Flow
After `legacy.c` selects the backend, common MTRR requests flow through `cyrix_mtrr_ops`. ARR reads temporarily enable MAPEN, while writes use `prepare_set()` and `post_set()` to place the CPU in a safe state around cache-policy updates.

## Dependencies
- Uses Cyrix-specific processor headers, x86 CR0/CR4 helpers, `mtrr.h`, and common validation/WC helpers.

## Integration Points
- Selected via `mtrr_set_if()` for CPUs advertising `X86_FEATURE_CYRIX_ARR`.
- Exposed to the generic MTRR core through the shared `struct mtrr_ops`.

## Risks
- The code directly manipulates CCR registers and cache-control bits; ordering bugs here are high risk.
- ARR7 has different size semantics and type encodings than ARR0-ARR6, which makes slot-selection logic easy to break.
- Uses bytewise access into encoded base values, so endianness/layout assumptions are deliberate and low-level.

## Test/Build Signals
- Build signal: compiled only on 32-bit legacy builds.
- Runtime signal: slot allocation can fail with `-ENOSPC` when all suitable ARRs are occupied.
- Behavioral signal: backend reuses `generic_validate_add_page()` and advertises positive WC support.
