# Research: sources/linux/arch/sh/mm/alignment.c

## Purpose
- Tracks and reports SH alignment-fault policy/statistics, exposing runtime control and debug visibility for unaligned access handling.

## Important APIs/Data Structures
- Important elements include the global alignment policy counters, proc/debug output helpers, and `alignment_init()`.
- Locally defined functions include inc_unaligned_byte_access, inc_unaligned_word_access, inc_unaligned_dword_access, inc_unaligned_multi_access, inc_unaligned_user_access, inc_unaligned_kernel_access.

## Control Flow
- The file maintains counters/policy state, formats them for seq-file readers, and registers its control/reporting interface during fs init.

## Dependencies
- Includes architecture and kernel interfaces: linux/module.h, linux/kernel.h, linux/seq_file.h, linux/proc_fs.h, linux/uaccess.h, linux/ratelimit.h, asm/alignment.h, asm/processor.h.
- Depends on procfs/seq_file style interfaces and the trap code that updates alignment fault statistics.

## Integration Points
- Registers setup/init hooks: fs_initcall(alignment_init);.
- Provides the policy/reporting side of the unaligned-access handling implemented in trap code.

## Risks
- Poorly synchronized statistics or misleading policy output can hinder diagnosis of real unaligned-access bugs.

## Test/Build Signals
- File size is 189 lines, which is a rough signal of maintenance complexity and review surface.
- `fs_initcall(alignment_init)` is the build/runtime hook; validation needs reading the exported stats after induced alignment faults.
