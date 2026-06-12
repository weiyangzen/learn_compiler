# Research: sources/linux/include/linux/dma/k3-event-router.h

## Purpose
This header defines the minimal TI K3 event router data passed to consumers that need mapped event outputs.

## Important APIs/Data Structures
`struct k3_event_route_data` contains a Linux IRQ number and an event output index.

## Control Flow
Platform code or TI system firmware glue resolves an event route and returns the IRQ/output pair to a DMA or peripheral consumer.

## Dependencies
It depends on TI K3 event routing implementation elsewhere and standard IRQ numbering.

## Integration Points
The structure is used by K3 DMA and peripheral glue that must connect hardware event sources to Linux interrupts.

## Risks
IRQ and output values must be kept consistent with firmware routing. Stale routing data can make a consumer wait on the wrong interrupt.

## Test/Build Signals
Signals include K3 platform builds, successful event allocation, interrupt delivery on the returned IRQ, and cleanup or reuse of event outputs.
