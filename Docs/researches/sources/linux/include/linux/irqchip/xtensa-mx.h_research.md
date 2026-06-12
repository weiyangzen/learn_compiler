# Research: sources/linux/include/linux/irqchip/xtensa-mx.h

## Purpose
This header declares legacy initialization for the Xtensa MX interrupt distributor.

## Important APIs and Data Structures
It forward-declares `struct device_node` and exposes `xtensa_mx_init_legacy(struct device_node *interrupt_parent)`.

## Control Flow
Xtensa platform interrupt setup calls the legacy initializer with the parent interrupt node to register the MX distributor with the IRQ subsystem.

## Dependencies
The header depends only on Device Tree node declarations.

## Integration Points
It integrates Xtensa MX interrupt distribution with firmware-described interrupt parents and generic IRQ handling.

## Risks
If the parent node is wrong or absent, interrupt hierarchy setup can fail and child interrupts will not route correctly.

## Test/Build Signals
Builds should include Xtensa MX support. Runtime tests should verify legacy initialization and delivery of interrupts through the MX distributor.
