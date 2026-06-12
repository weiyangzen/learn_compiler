# Research: sources/linux/arch/mips/lib/memcpy.S

## Purpose
- Provides the hand-optimized MIPS implementations of `memcpy`, `memmove`, and raw user-copy routines.

## Important APIs/Data Structures
- Exported symbols are `memmove`, `memcpy`, `__raw_copy_from_user`, and `__raw_copy_to_user`, with internal reverse-copy support in `__rmemcpy`.
- The file uses large macro expansions to specialize copy strategy for alignment, cache behavior, exception handling, and EVA versus legacy user access.

## Control Flow
- `memmove` checks overlap and either falls through to forward-copy `memcpy` or redirects to the reverse byte-copy helper `__rmemcpy`.
- `memcpy` returns the destination pointer and then executes the macro-generated copy engine, while raw user-copy entry points reuse the same machinery but expose the uncopied-length convention.
- EVA builds emit separate raw-copy symbols using EVA load/store sequences for correct user address translation.

## Dependencies
- Depends on MIPS assembly helper headers, export support, and configuration such as `CONFIG_EVA` and `CONFIG_HAVE_PLAT_MEMCPY`.
- Exception-table support is critical for the user-copy variants.

## Integration Points
- Backs some of the most fundamental memory-move primitives in the kernel on MIPS and underlies user-copy machinery in arch code.

## Risks
- This is highly tuned assembly where alignment, overlap, and exception semantics all matter; regressions can corrupt arbitrary kernel or user data.
- User-copy and plain-copy semantics intentionally differ, so symbol mix-ups would be serious.

## Test/Build Signals
- Validation is successful assembly plus correct operation of generic memory and user-copy paths under stress and fault conditions.
