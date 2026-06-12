# Research: sources/linux/arch/powerpc/mm/ptdump/bats.c

## Purpose
- Implements a debugfs dump of Block Address Translation (BAT) registers for Book3S 32-bit style systems.
- Turns raw BAT SPR contents into readable virtual-range, physical-base, permission, and cache-attribute output.

## Important APIs/Data Structures
- `bat_show_603()` decodes one BAT pair into range, physical address, access mode, and WIMG-style attributes.
- `bats_show()` emits the full instruction BAT and data BAT tables, and `bats_init()` registers the debugfs file `block_address_translation`.

## Control Flow
- The show routine prints all four baseline IBAT/DBAT entries and conditionally extends to BAT4-7 when `MMU_FTR_USE_HIGH_BATS` is present.
- Each BAT is read directly from SPRs at display time, so the output reflects current hardware state rather than cached software mirrors.

## Dependencies
- Depends on debugfs, `pt_dump_size()` from the common ptdump layer, and BAT/feature definitions from PowerPC MMU headers.

## Integration Points
- Built only when `CONFIG_PTDUMP_DEBUGFS` and `CONFIG_PPC_BOOK3S_32` are enabled according to `ptdump/Makefile`.
- Complements the generic page-table dump by exposing older BAT-based mappings that are not obvious from Linux page tables alone.

## Risks
- This is observability code, but inaccurate decoding would confuse anyone debugging low-level mapping issues on BAT-capable systems.
- Because it reads live SPRs, output can differ across CPUs if used on systems with per-CPU BAT programming assumptions.

## Test/Build Signals
- Registers a debugfs file through `device_initcall`, which is the primary runtime signal that the feature is active.
- There are no tests in the file; useful validation is comparing debugfs output against known BAT setup on supported hardware or emulators.
