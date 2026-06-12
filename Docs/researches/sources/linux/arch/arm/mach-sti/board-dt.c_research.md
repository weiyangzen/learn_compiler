# Research: sources/linux/arch/arm/mach-sti/board-dt.c

## Purpose
- Registers the device-tree machine descriptor and any architecture callbacks exposed from this directory.
- It is keyed to DT compatibles or registration strings such as `st,stih407, st,stih410, st,stih418`.

## Important APIs/Data Structures
- The machine descriptor wires `.dt_compat	= stih41x_dt_match, .l2c_aux_val	= L2C_AUX_CTRL_SHARED_OVERRIDE |, .l2c_aux_mask	= 0xc0000fff, .smp		= smp_ops(sti_smp_ops)`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.dt_compat	= stih41x_dt_match, .l2c_aux_val	= L2C_AUX_CTRL_SHARED_OVERRIDE |, .l2c_aux_mask	= 0xc0000fff, .smp		= smp_ops(sti_smp_ops)` for the ARM machine lifecycle.
- Device-tree matching or platform registration is anchored by `st,stih407, st,stih410, st,stih418`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `asm/hardware/cache-l2x0.h, asm/mach/arch.h, smp.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `smp.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(STM, "STi SoC with Flattened Device Tree")`, DT matching against `st,stih407, st,stih410, st,stih418`.
- It also shares state or declarations with sibling files through `smp.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
