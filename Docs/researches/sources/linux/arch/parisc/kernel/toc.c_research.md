# Research: sources/linux/arch/parisc/kernel/toc.c

## Purpose
Handles TOC machine-check style entry by reconstructing pt_regs from PIM data, serializing crash output, and rebooting the system.

## Important APIs/Data Structures
- Functions: `toc20_to_pt_regs()`, `toc11_to_pt_regs()`, `toc_intr()`, `setup_toc()`.
- Key data structures: `struct pdc_toc_pim_20`, `struct pdc_toc_pim_11`.

## Control Flow
The handler chooses the correct firmware PIM format, copies it into `pt_regs`, optionally enters kgdb, serializes register/backtrace printing with `toc_lock`, and finally reboots from CPU0 after giving other CPUs time to dump their state.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/kgdb.h>`, `<linux/printk.h>`, `<linux/sched/debug.h>`, `<linux/delay.h>`, `<linux/reboot.h>`, `<asm/pdc.h>`, `<asm/pdc_chassis.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Registers initialization hooks through `early_initcall(setup_toc)`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Build/runtime hook signal: `early_initcall(setup_toc)` is present in the source.
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
