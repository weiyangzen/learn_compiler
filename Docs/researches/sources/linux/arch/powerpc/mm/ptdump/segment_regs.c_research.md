# Research: sources/linux/arch/powerpc/mm/ptdump/segment_regs.c

## Purpose
- Implements a debugfs dump of PowerPC segment registers for 32-bit Book3S-style address segmentation.
- Provides observability into VSID, key, no-execute, and device-segment settings that sit outside normal page-table dumps.

## Important APIs/Data Structures
- `seg_show()` decodes one segment register into virtual-range, kernel/user keys, and either device or VSID details.
- `sr_show()` iterates user then kernel segment slots, and `sr_init()` registers the `segment_registers` debugfs file under `arch_debugfs_dir`.

## Control Flow
- The show path iterates segments from `0` through the user-space limit rounded to 256M boundaries, then prints the remaining kernel segments up to 16 total slots.
- Each read uses `mfsr()` directly, so the dump reflects current hardware register contents.

## Dependencies
- Depends on debugfs and on segment-register accessors/macros from the PowerPC architecture headers brought in transitively.

## Integration Points
- Built only for Book3S32 debugfs configurations according to `ptdump/Makefile`.
- Complements `kernel_page_tables` and `block_address_translation` by showing the segment-level translation context.

## Risks
- Decoder bugs would mislead low-level debugging even though they would not affect actual translation behavior.
- The file assumes the classic 16-segment model; it is not useful on MMU families without this segmentation architecture.

## Test/Build Signals
- A `segment_registers` debugfs file created at `device_initcall` time is the main runtime signal.
- No tests are present; correctness is normally checked by comparing output to expected segment layout on 32-bit Book3S systems.
