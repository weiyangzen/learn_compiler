# Research: sources/linux/arch/m68k/ifpsp060/os.S

## Purpose
Implements the shared operating-system memory access and trap call-outs required by both the 68060 FPSP and ISP sample packages.

## Important APIs/Data Structures
- Exported memory helpers: `_060_dmem_write`, `_060_imem_read`, `_060_dmem_read`, `_060_dmem_read_byte`, `_060_dmem_read_word`, `_060_imem_read_word`, `_060_dmem_read_long`, `_060_imem_read_long`, `_060_dmem_write_byte`, `_060_dmem_write_word`, `_060_dmem_write_long`.
- Optional block-copy helpers: `_copyout`, `_copyin` in the `#if 0` section.
- Exported exception exits: `_060_real_trace`, `_060_real_access`.
- Uses the saved SR at `0x4(%a6)` to distinguish supervisor versus user-space access.

## Control Flow
- The byte-stream helpers `_060_dmem_write` and `_060_[id]mem_read` loop byte-by-byte, using plain `move.b` for supervisor accesses and `movs.b` for user-space accesses.
- The fixed-width read/write helpers choose between direct supervisor moves and `movs.{b,w,l}` user accesses, returning the data in `%d0` and success/failure in `%d1`.
- `_060_real_trace` and `_060_real_access` are the sample call-outs for trace and access-error conditions; the latter synthesizes a failure return in `%d1`.
- The disabled `_copyin`/`_copyout` section documents an alternate non-inlined strategy if the kernel lacks equivalents.

## Dependencies
- Includes `<linux/linkage.h>`.
- Assumes the caller has set up the 060 package frame and, for the optional copy routines, correct SFC/DFC state.
- Shares symbols with the call-out tables in `fskeleton.S` and `iskeleton.S`.

## Integration Points
- Supplies the memory-access callbacks referenced from both `_FP_CALL_TOP` and `_I_CALL_TOP`.
- Encodes the Linux/m68k policy of using single `movs` operations for short user accesses instead of heavier copy routines.

## Risks
- User/supervisor distinction is driven by one saved-SR bit; frame corruption would redirect accesses to the wrong address space.
- The per-access helpers assume aligned/simple hardware semantics for `movs`; behavior around faulting user addresses depends on outer exception handling.
- Because these are sample integration routines, they may not be sufficient if a kernel needs sleeping copy semantics for larger transfers.

## Test/Build Signals
- No self-tests.
- Build-time correctness is visible through successful linkage from both 060 skeleton call-out tables.
- Runtime validation should cover user and supervisor reads/writes for all supported widths plus trace/access-error handoff behavior.
