# Research: sources/linux/include/linux/irqchip/xtensa-pic.h

## Purpose
This header declares legacy initialization for the Xtensa built-in interrupt controller.

## Important APIs and Data Structures
It forward-declares `struct device_node` and exposes `xtensa_pic_init_legacy(struct device_node *interrupt_parent)`.

## Control Flow
Xtensa platform setup calls the initializer with the interrupt parent node to bring up the built-in PIC.

## Dependencies
The header depends only on Device Tree node declarations.

## Integration Points
It integrates the Xtensa built-in PIC with generic IRQ setup and legacy platform initialization.

## Risks
Incorrect parent selection or missing legacy init prevents CPU interrupt lines from mapping to Linux IRQs.

## Test/Build Signals
Builds should include Xtensa PIC support. Runtime tests should confirm interrupt mapping and delivery on Xtensa platforms.
