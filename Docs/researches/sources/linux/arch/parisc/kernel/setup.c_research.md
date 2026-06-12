# Research: sources/linux/arch/parisc/kernel/setup.c

## Purpose
Coordinates early PARISC boot setup: command-line import, memory/cache/paging initialization, fixed resource claims, and final hardware bring-up.

## Important APIs/Data Structures
- Functions: `setup_cmdline()`, `dma_ops_init()`, `setup_arch()`, `c_start()`, `c_next()`, `c_stop()`, `parisc_init_resources()`, `parisc_init()`, `start_parisc()`.
- Key data structures: `struct pdc_coproc_cfg`.
- Notable macros/constants: `PCI_DEBUG`.

## Control Flow
The boot path runs `setup_arch()` early to import unwind info, set per-CPU mode, gather firmware data, inventory memory, and initialize paging. Later `parisc_init()` claims fixed bus resources, inventories devices, initializes chassis state, flushes caches/TLBs, and calls `processor_init()`.

## Dependencies
- Direct header dependencies include `<linux/kernel.h>`, `<linux/initrd.h>`, `<linux/init.h>`, `<linux/console.h>`, `<linux/seq_file.h>`, `<linux/pci.h>`, `<linux/proc_fs.h>`, `<linux/export.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Registers initialization hooks through `arch_initcall(parisc_init)`.
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `PCI_DEBUG`, so table or mask drift can be high impact.

## Test/Build Signals
- Build/runtime hook signal: `arch_initcall(parisc_init)` is present in the source.
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
