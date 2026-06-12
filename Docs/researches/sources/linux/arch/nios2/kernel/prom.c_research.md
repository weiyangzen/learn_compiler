# Research: sources/linux/arch/nios2/kernel/prom.c

## Purpose
This translation unit implements firmware or device-tree handoff code for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `early_init_devtree`.
- The file is built around dependencies from `<linux/init.h>`, `<linux/types.h>`, `<linux/memblock.h>`, `<linux/of.h>`, `<linux/of_fdt.h>`, `<linux/io.h>`.

## Control Flow
- The source is organized around `early_init_devtree`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/init.h>`, `<linux/types.h>`, `<linux/memblock.h>`, `<linux/of.h>`, `<linux/of_fdt.h>`, `<linux/io.h>`, `<asm/sections.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_OF`, `CONFIG_NIOS2_DTB_AT_PHYS_ADDR`, `CONFIG_NIOS2_DTB_PHYS_ADDR`, `CONFIG_BUILTIN_DTB`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_OF`, `CONFIG_NIOS2_DTB_AT_PHYS_ADDR`, `CONFIG_NIOS2_DTB_PHYS_ADDR`, `CONFIG_BUILTIN_DTB`.
- Link-time visibility of routines like `early_init_devtree` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
