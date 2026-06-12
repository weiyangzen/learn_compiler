# Research: sources/linux/arch/arm/kernel/vdso.c

## Purpose
- Builds and installs the ARM VDSO mapping, then patches out time-related entry points when the architected virtual counter is unavailable or unusable.

## Important APIs/Data Structures
- Key C entry points include __ro_after_init, cntvct_functional, vdso_nullpatch_one, patch_vdso, vdso_init, arm_install_vdso.
- Important file-local types include struct vm_area_struct, struct elfinfo, struct device_node, struct page.
- Compatibility matching is driven by device-tree strings such as np = of_find_compatible_node(NULL, NULL, "arm,armv7-timer");; np = of_find_compatible_node(NULL, NULL, "arm,armv8-timer");; if (of_property_read_bool(np, "arm,cpu-registers-not-fw-configured")).

## Control Flow
- Boot-time `vdso_init()` validates the embedded ELF image, captures its text pages, patches selected dynamic symbols through `patch_vdso()`, and later `arm_install_vdso()` maps VVAR and VDSO pages into each mm.
- Initialization registration appears through arch_initcall(vdso_init);.

## Dependencies
- Direct dependencies include linux/cache.h, linux/vdso_datastore.h, linux/elf.h, linux/err.h, linux/kernel.h, linux/mm.h, linux/of.h, linux/printk.h, linux/slab.h, linux/vmalloc.h, asm/arch_timer.h, asm/barrier.h.

## Integration Points
- Ties together the embedded VDSO image, arch timer DT discovery, VVAR mapping helpers, and per-mm `context.vdso` bookkeeping.

## Risks
- If timer capability probing or ELF patching is wrong, userspace can see broken VDSO symbols or take a misleading fast path for time syscalls.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_ARM_ARCH_TIMER.
- Initialization visibility comes from arch_initcall(vdso_init);.
- `arch_initcall(vdso_init)` and the embedded ELF/VDSO page accounting are the clearest build and boot-time signals for this file.
