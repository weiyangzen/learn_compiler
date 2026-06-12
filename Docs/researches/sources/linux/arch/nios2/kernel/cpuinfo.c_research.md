# Research: sources/linux/arch/nios2/kernel/cpuinfo.c

## Purpose
This translation unit implements CPU identification reporting and exported cpuinfo state for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `pr_err`, `setup_cpuinfo`, `show_cpuinfo`, `cpuinfo_stop`.
- Important macros and constants include `err_cpu`.
- The file is built around dependencies from `<linux/kernel.h>`, `<linux/init.h>`, `<linux/delay.h>`, `<linux/seq_file.h>`, `<linux/string.h>`, `<linux/of.h>`.

## Control Flow
- The source is organized around `pr_err`, `setup_cpuinfo`, `show_cpuinfo`, `cpuinfo_stop`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/kernel.h>`, `<linux/init.h>`, `<linux/delay.h>`, `<linux/seq_file.h>`, `<linux/string.h>`, `<linux/of.h>`, `<asm/cpuinfo.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_HW_DIV_SUPPORT`, `CONFIG_NIOS2_HW_MUL_SUPPORT`, `CONFIG_NIOS2_HW_MULX_SUPPORT`, `CONFIG_NIOS2_BMX_SUPPORT`, `CONFIG_NIOS2_CDX_SUPPORT`, `CONFIG_NIOS2_ICACHE_SIZE`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_HW_DIV_SUPPORT`, `CONFIG_NIOS2_HW_MUL_SUPPORT`, `CONFIG_NIOS2_HW_MULX_SUPPORT`, `CONFIG_NIOS2_BMX_SUPPORT`, `CONFIG_NIOS2_CDX_SUPPORT`, `CONFIG_NIOS2_ICACHE_SIZE`.
- Link-time visibility of routines like `pr_err`, `setup_cpuinfo`, `show_cpuinfo`, `cpuinfo_stop` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
