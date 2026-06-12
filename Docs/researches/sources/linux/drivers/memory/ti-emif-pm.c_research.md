# Research: sources/linux/drivers/memory/ti-emif-pm.c

## Purpose
This file implements the TI AM33xx/AM43xx EMIF SRAM power-management driver. It allocates SRAM code/data areas, copies low-level EMIF suspend/resume assembly into SRAM, prepares callable PM function addresses, configures self-refresh delay, and exports helper APIs for other PM code.

## Important APIs and Data Structures
- `struct ti_emif_data` stores SRAM physical/virtual addresses, SRAM gen-pools, EMIF PM data, and the table of SRAM PM function entry points.
- `sram_suspend_address()` converts assembly symbol offsets into SRAM virtual addresses for suspend-time calls with MMU enabled.
- `sram_resume_address()` converts symbol offsets into SRAM physical addresses for resume-time calls before MMU is enabled.
- `ti_emif_alloc_sram()` obtains code/data SRAM pools, allocates regions, computes function pointers, and fills `pm_data`.
- `ti_emif_push_sram()` copies the assembly blob and PM data into SRAM using `sram_exec_copy()`.
- `ti_emif_copy_pm_function_table()` exports the SRAM function table to another SRAM pool.
- `ti_emif_get_mem_type()` exports the SDRAM type read from EMIF config.
- `ti_emif_probe()` maps EMIF registers, configures self-refresh delay, allocates/copies SRAM code, and sets the singleton `emif_instance`.

## Control Flow
Probe allocates driver state, records the SoC register-layout selector from OF match data, maps the EMIF register resource, stores the physical base, applies the JEDEC-related self-refresh delay workaround, allocates SRAM code/data regions, copies code and PM data into SRAM, and publishes the singleton. Resume checks whether the SRAM code was lost and recopies it if needed. Remove clears the singleton and frees SRAM allocations.

## Dependencies
- Uses Linux genalloc, SRAM, platform, OF, I/O, module, and PM APIs.
- Includes `emif.h` and `linux/ti-emif-sram.h` for register offsets, SRAM data layouts, and assembly symbols.
- Depends on `ti-emif-sram-pm.S` symbols such as `ti_emif_sram`, `ti_emif_save_context`, and `ti_emif_sram_sz`.
- Compatible strings distinguish AM3352 and AM4372 EMIF SRAM layouts.

## Integration Points
- Other low-power code can call `ti_emif_copy_pm_function_table()` to obtain SRAM-resident PM entry points.
- `ti_emif_get_mem_type()` exposes the active SDRAM type to other modules.
- The device tree must provide two SRAM phandles/pools: one for executable code and one for saved register data.
- Assembly PM code consumes the copied `ti_emif_pm_data` block.

## Risks
- The singleton `emif_instance` means the driver assumes one active EMIF PM instance.
- SRAM allocation or copy failures abort probe and require careful freeing.
- Suspend/resume function addresses differ between MMU-on virtual calls and MMU-off physical calls; mixing them would break low-power transitions.
- The self-refresh delay workaround writes hardware PM registers unconditionally during probe.

## Test and Build Signals
- Build signal is successful compilation and linkage with the SRAM assembly symbols.
- Probe logs/errors should validate SRAM pools, MMIO resource mapping, and successful SRAM copies.
- Suspend/resume testing should verify SRAM code survives or is recopied and that exported function tables point into SRAM.
