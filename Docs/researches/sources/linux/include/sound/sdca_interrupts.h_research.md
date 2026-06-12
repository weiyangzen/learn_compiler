# Research: sources/linux/include/sound/sdca_interrupts.h

## Purpose
This header defines SDCA interrupt bookkeeping and helper APIs for mapping SDCA control/entity interrupt positions onto Linux IRQ handling through regmap IRQ support.

## Important APIs and Data Structures
`SDCA_MAX_INTERRUPTS` limits active SDCA interrupt slots to 31 because the final bit is reserved. `struct sdca_interrupt` stores the interrupt name, device, device and function regmaps, owning ASoC component, associated SDCA function/entity/control, private handler data, and allocated IRQ number. `struct sdca_interrupt_info` owns the `regmap_irq_chip`, `regmap_irq_chip_data`, fixed interrupt array, and mutex protecting interrupt assignment. Public APIs allocate, populate, request, free, clean up, enable, and disable SDCA IRQs.

## Control Flow
A caller allocates top-level interrupt info with `sdca_irq_allocate()`, performs early function-level population when needed, then populates full component-aware interrupt entries after ASoC component creation. Individual consumers request named SDCA IRQ positions with a handler and private data. Enable helpers activate early or full interrupt delivery, while disable and cleanup helpers tear down mappings.

## Dependencies
The header depends on Linux IRQ handler types, mutexes, regmap IRQ chips, device objects, ASoC components, and SDCA parsed function/entity/control data. It is intended to work with the SDCA regmap and function metadata headers.

## Integration Points
It is the bridge between SDCA descriptor interrupt positions and regular Linux IRQ handlers used by SDCA jack, HID, UMP, and control notification code. The `component` field binds interrupt handling back into the ASoC component that owns ALSA-facing controls.

## Risks
Interrupt slot assignment must honor `SDCA_MAX_INTERRUPTS` and reserved bits. Incorrect association between an interrupt and its SDCA control can send jack/HID/control events to the wrong handler. The shared `irqs` array requires mutex protection across functions, and regmap IRQ data must outlive requested handlers.

## Test and Build Signals
Build signals include regmap IRQ and ASoC SDCA users compiling. Runtime signals include successful IRQ allocation, correct request/free pairing, no duplicate IRQ slot ownership, expected jack/HID/control notifications, and clean teardown without dangling regmap IRQ data.
