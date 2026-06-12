# Research: sources/linux/arch/arm/mach-sa1100/include/mach/collie.h

## Purpose
This header captures Collie handheld board wiring on top of SA1100 and companion chips. It maps gpiolib numbers, direct-register GPIO masks, IRQ aliases, SCOOP GPIO usage, and Toshiba analog frontend GPIO assignments.

## Important APIs/Data Structures
Key definitions include `COLLIE_SCOOP_GPIO_BASE`, `COLLIE_GPIO_*` user-facing GPIO numbers, `_COLLIE_GPIO_*` raw bitmasks for direct SA1100 register access, and `COLLIE_IRQ_*` aliases that connect board wiring to the generic interrupt map. The `COLLIE_SCOOP_IO_DIR` and `COLLIE_SCOOP_IO_OUT` masks summarize SCOOP direction and default output policy.

## Control Flow
The file is declarative only. Board drivers use these constants to request GPIOs, set IRQ handlers, and initialize SCOOP or UCB1x00 related pins with consistent numbering.

## Dependencies
It depends on `hardware.h` for `GPIO_MAX` and on external SCOOP and UCB IO bit definitions that are expected to be present in the wider kernel include graph. IRQ aliases depend on `mach/irqs.h` numbering staying stable.

## Integration Points
The header sits between generic SA1100 GPIO/IRQ code and Collie-specific device drivers such as CF, touch, remote control, and power-management support. It also helps bridge legacy direct-register users with newer gpiolib-style users by exposing both naming schemes.

## Risks
The board has several GPIO domains, and the file mixes SA1100 GPIOs with companion-chip offsets. Callers that confuse raw GPIO numbers, IRQ aliases, and off-chip GPIO numbering can select the wrong controller or signal polarity.

## Test/Build Signals
Build signals are mainly inclusion by Collie board code without undefined symbols. Runtime signals would be working key, CF, wakeup, battery, IR, and audio paths on Collie hardware with interrupts mapped to the expected lines.
