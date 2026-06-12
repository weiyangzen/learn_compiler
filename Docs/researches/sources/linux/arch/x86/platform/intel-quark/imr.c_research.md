# Research: sources/linux/arch/x86/platform/intel-quark/imr.c

## Purpose
This file implements the Intel Quark Isolated Memory Region driver, which programs hardware regions that deny selected agents access to protected memory ranges.

## Important APIs/Data Structures
- `struct imr_device` stores initialization state, locking, register base, and IMR count.
- `struct imr_regs` mirrors one IMR register tuple: low/high address and read/write masks.
- Exported APIs `imr_add_range()` and `imr_remove_range()` let other code create and tear down IMRs.
- `imr_read()` and `imr_write()` are the low-level IOSF MBI register accessors.
- `imr_fixup_memmap()` removes firmware boot IMRs and installs a kernel text/rodata IMR during init.
- `imr_dbgfs_state_show()` exposes current IMR state in debugfs.

## Control Flow
- `imr_init()` runs at `device_initcall`, rejects unsupported CPUs or missing IOSF-MBI access, initializes the singleton device, registers debugfs output, and sanitizes existing IMRs.
- `imr_add_range()` validates alignment and size, rejects disabled-value encodings, checks all existing IMRs for overlap, finds a free slot, then programs the hardware.
- If a write fails, the code attempts a best-effort rollback to the disabled IMR encoding.
- Removal can be done by explicit index or by exact base/size match, but locked IMRs are skipped.

## Dependencies
- Uses Quark-specific constants from `<asm/imr.h>` and IOSF sideband access from `<asm/iosf_mbi.h>`.
- Depends on CPU identification via `x86_match_cpu()`.
- Integrates with debugfs and direct memory symbol boundaries like `_text` and `__end_rodata`.

## Integration Points
- Exported add/remove APIs can be used by other kernel code that needs Quark memory isolation.
- Initialization reprograms firmware-established IMRs so downstream DMA agents do not trip stale boot protections.
- Debugfs `imr_state` provides observability for operators and developers.

## Risks
- IMR programming is security- and stability-sensitive; malformed ranges can trigger system resets on access violations.
- The driver intentionally forbids overlapping IMRs for simplicity even if hardware allows them.
- IOSF write failures leave hardware in potentially undefined protection states, which the code acknowledges as dangerous.

## Test/Build Signals
- Built when `CONFIG_INTEL_IMR` is enabled.
- Runtime signals include debugfs state, boot logs about protecting kernel text/rodata, and errors on range validation or IOSF failures.
