# Research: sources/linux/arch/arm/mach-stm32/board-dt.c

## Purpose
- Registers the device-tree machine descriptor and any architecture callbacks exposed from this directory.
- It is keyed to DT compatibles or registration strings such as `st,stm32f429, st,stm32f469, st,stm32f746, st,stm32f769, st,stm32h743, and 7 more`.

## Important APIs/Data Structures
- The machine descriptor wires `.dt_compat = stm32_compat, .restart = armv7m_restart`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.dt_compat = stm32_compat, .restart = armv7m_restart` for the ARM machine lifecycle.
- Device-tree matching or platform registration is anchored by `st,stm32f429, st,stm32f469, st,stm32f746, st,stm32f769, st,stm32h743, and 7 more`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/kernel.h, asm/mach/arch.h, asm/v7m.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(STM32DT, "STM32 (Device Tree Support)")`, DT matching against `st,stm32f429, st,stm32f469, st,stm32f746, st,stm32f769, st,stm32h743, and 7 more`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
