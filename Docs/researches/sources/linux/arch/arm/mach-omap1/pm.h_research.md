# Research: sources/linux/arch/arm/mach-omap1/pm.h

## Purpose
Defines OMAP1 power-management constants, register offsets, save-state enums, helper macros, and external PM/SRAM/serial suspend interfaces shared between C and assembly PM code.

## Important APIs/data structures
- Register/offset macros such as `CLKGEN_REG_ASM_BASE`, `ARM_IDLECT1_ASM_OFFSET`, and `EMIFF_SDRAM_CONFIG_ASM_OFFSET` used by `sleep.S`.
- Power-management bitmasks like `SELF_REFRESH_MODE`, `IDLE_EMIFS_REQUEST`, and SoC-specific sleep request values.
- Function declarations for `omap1_pm_idle()`, `omap1_pm_suspend()`, `omap1510_cpu_suspend()`, and `omap1610_cpu_suspend()`.
- Save/restore helper macros `ARM_SAVE`, `DSP_SAVE`, `ULPD_SAVE`, `MPUI1510_SAVE`, `MPUI1610_SAVE` and matching restore/show variants.
- Enum types `arm_save_state`, `dsp_save_state`, `ulpd_save_state`, `mpui1510_save_state`, and `mpui1610_save_state` that size and index the state arrays in `pm.c`.

## Control flow
This header does not execute control flow itself, but it shapes the PM flow by defining the exact state slots and constants used by `pm.c` and `sleep.S`. The macros enforce a shared contract between C save/restore code and low-level assembly suspend logic.

## Dependencies
Includes `linux/soc/ti/omap1-io.h` for address translation and `linux/clk.h` for non-assembler declarations. It assumes `arm_sleep_save[]` and related arrays exist in `pm.c` and that CPU-specific suspend entry points are provided by assembly.

## Integration points
Included by OMAP1 PM C and assembly sources. The serial wake declarations optionally map to no-op macros when `CONFIG_OMAP_SERIAL_WAKE` is disabled, which lets `pm.c` compile regardless of feature selection.

## Risks
The header encodes many magic constants and register semantics from legacy hardware. Any mismatch between enum ordering, state array sizing, and save/restore macro usage would silently corrupt suspend state. Because assembler-visible constants are duplicated here, edits require discipline across both C and assembly consumers.

## Test/build signals
Build-time signals are strong: missing suspend symbols or mismatched config guards would fail compilation or linkage. Runtime validation is indirect through successful suspend/resume behavior and debug register dumps from `pm.c`.
