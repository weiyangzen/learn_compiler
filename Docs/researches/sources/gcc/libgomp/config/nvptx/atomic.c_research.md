# Research: sources/gcc/libgomp/config/nvptx/atomic.c

## Purpose
Brings in generic atomic helpers for NVPTX and adds a 16-byte compare-and-swap compatibility shim needed by some host-generated offload code.

## Important APIs/Data Structures
- Includes `../../atomic.c` for the common runtime atomic implementation.
- Defines `__sync_val_compare_and_swap_16`.

## Control Flow
- `__sync_val_compare_and_swap_16` casts the pointer to `volatile __int128 *`, initializes `expected` from `oldval`, performs `__atomic_compare_exchange_n`, and returns the observed value.

## Dependencies
- Includes `libgomp.h` and the shared `../../atomic.c`.
- Depends on compiler support for 128-bit integers and `__atomic_compare_exchange_n`.

## Integration Points
- Covers offloaded code paths where the compiler still emits legacy `__sync_*` 16-byte CAS builtins instead of newer `__atomic_*` calls.

## Risks
- 128-bit atomics may still require lower-layer support on some toolchains; the comment notes fallback to libatomic may eventually disappear.
- Device atomic semantics must match host expectations for offloaded code generation.

## Test/Build Signals
- Build signal is successful compilation of `__int128` CAS support for NVPTX.
- Runtime signal would come from offloaded programs using 16-byte atomic compare-and-swap.
