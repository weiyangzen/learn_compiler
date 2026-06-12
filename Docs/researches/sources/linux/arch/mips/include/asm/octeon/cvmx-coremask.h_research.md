# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-coremask.h

## Purpose
This header provides a minimal bitmap abstraction for representing sets of Octeon cores, including sparse numbering on multi-node parts. It is used to select cores for startup, role assignment, and boot-time coordination.

## Important APIs/Data Structures
- Capacity macros: `CVMX_MIPS_MAX_CORES`, `CVMX_COREMASK_ELTSZ`, and `CVMX_COREMASK_BMPSZ`.
- `struct cvmx_coremask` stores a fixed 1024-bit bitmap as `u64 coremask_bitmap[16]`.
- Inline helpers: `cvmx_coremask_is_core_set`, `cvmx_coremask_copy`, `cvmx_coremask_set64`, and `cvmx_coremask_clear_core`.

## Control Flow
The functions are simple index-and-bit operations. They compute the containing word with division, the bit offset with modulo, and then test, copy, set, or clear the corresponding bit.

## Dependencies
- Relies on ambient definitions for `u64`, `uint64_t`, `bool`, and `memcpy`.
- The numbering semantics are tied to COP0_EBASE and `rdhwr 0`, which matters for cross-file interpretation of core IDs.

## Integration Points
- `cvmx_bootinfo.h` embeds `struct cvmx_coremask` as `ext_core_mask`.
- Multi-core initialization code can use the helpers to filter or assign work by physical core number.
- Sparse-node systems rely on this wider bitmap instead of narrow legacy masks.

## Risks
- The helper functions do not bounds-check `core`, so invalid indices can walk past the bitmap.
- `cvmx_coremask_set64()` only sets the low 64 bits, which is useful but easy to misuse as “set all cores.”
- The API is intentionally small; callers needing set/add/iterate helpers must implement them correctly themselves.

## Test/Build Signals
- Build validation is trivial inclusion and inlining.
- Runtime confidence comes from bit-operation unit tests or startup assertions covering low, high, and sparse core IDs.
