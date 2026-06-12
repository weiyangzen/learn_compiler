# Research: sources/linux/arch/nios2/kernel/setup.c

## Purpose
This translation unit implements early setup constants and boot-time handoff declarations for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `copy_exception_handler`, `copy_fast_tlb_miss_handler`, `nios2_boot_init`, `find_limits`, `adjust_lowmem_bounds`, `for_each_mem_range`.
- Exports architecture symbols including `memory_start`, `memory_end`.
- The file is built around dependencies from `<linux/export.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<linux/sched/task.h>`, `<linux/console.h>`.

## Control Flow
- The source is organized around `copy_exception_handler`, `copy_fast_tlb_miss_handler`, `nios2_boot_init`, `find_limits`, `adjust_lowmem_bounds`, `for_each_mem_range`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/export.h>`, `<linux/kernel.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<linux/sched/task.h>`, `<linux/console.h>`, `<linux/memblock.h>`, `<linux/initrd.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_PASS_CMDLINE`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_CMDLINE_FORCE`, `CONFIG_NIOS2_CMDLINE_IGNORE_DTB`, `CONFIG_CMDLINE`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because the file exports symbols to the rest of the architecture port, a local contract change can break distant callers without an obvious compile-time warning.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_PASS_CMDLINE`, `CONFIG_BLK_DEV_INITRD`, `CONFIG_CMDLINE_FORCE`, `CONFIG_NIOS2_CMDLINE_IGNORE_DTB`, `CONFIG_CMDLINE`.
- Link-time visibility of routines like `copy_exception_handler`, `copy_fast_tlb_miss_handler`, `nios2_boot_init`, `find_limits`, `adjust_lowmem_bounds`, `for_each_mem_range` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
