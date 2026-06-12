# Research: sources/linux/include/linux/ti-emif-sram.h

## Purpose
Defines TI AM33xx EMIF register-save structures and SRAM power-management function-table interfaces.

## Important APIs/Data Structures
`struct emif_regs_amx3` stores SDRAM timing, refresh, PM, OCP, LPDDR2, DLL, DDR PHY, and extended PHY control values. `struct ti_emif_pm_data` stores EMIF virtual/physical base addresses, SRAM config, and register block addresses. `struct ti_emif_pm_functions` stores offsets or addresses for save, restore, hardware leveling, self-refresh entry/exit, and abort routines. `ti_emif_asm_offsets()` emits assembly offsets.

## Control Flow
PM code copies SRAM-resident helper functions, saves EMIF context into `emif_regs_amx3`, enters/exits self-refresh, and restores context during low-power transitions.

## Dependencies
The header uses kbuild offset generation, kernel types, I/O memory annotations, physical addresses, and `struct gen_pool`.

## Integration Points
TI platform suspend/resume code, SRAM allocation, assembly helper code, and EMIF hardware programming share these layouts.

## Risks
Packed and aligned structures are consumed by assembly; offset drift breaks low-power code. The large `emif_ext_phy_ctrl_vals[120]` array must match hardware expectations. Physical and virtual addresses must be valid while SRAM code runs.

## Test/Build Signals
Build offset-generation targets and TI platform PM code. Runtime tests should validate suspend/resume, self-refresh entry/exit, memory type detection, and context restore after low-power states.
