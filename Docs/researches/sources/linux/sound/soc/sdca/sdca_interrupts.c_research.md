# Research: sources/linux/sound/soc/sdca/sdca_interrupts.c

## Purpose
This file implements SDCA interrupt allocation, IRQ chip setup, per-control IRQ registration, dispatch handlers, cleanup, and enable/disable helpers. It maps SDCA interrupt positions to regmap IRQs and routes known control interrupts to function-status, jack, HID, and FDL handlers.

## Important APIs/Data Structures
The file defines `regmap_irqs[]` and `sdca_irq_chip`, covering SDCA interrupt positions across the SoundWire SCP SDCA INT/INTMASK registers. Exported APIs include `sdca_irq_allocate()`, `sdca_irq_request()`, `sdca_irq_free()`, `sdca_irq_data_populate()`, `sdca_irq_populate_early()`, `sdca_irq_populate()`, `sdca_irq_cleanup()`, `sdca_irq_enable_early()`, `sdca_irq_enable()`, and `sdca_irq_disable()`.

Per-interrupt data lives in `struct sdca_interrupt_info` and `struct sdca_interrupt`, including device/function/component/regmap/entity/control/name/private state.

## Control Flow
`sdca_irq_allocate()` allocates shared interrupt info, initializes the regmap IRQ chip against the device-level regmap and parent IRQ, and seeds each interrupt with the device regmap. `sdca_irq_populate_early()` scans parsed controls before component registration and only registers FDL current-owner IRQs. `sdca_irq_populate()` later scans all controls with interrupt positions, populates interrupt data, allocates jack/FDL private state as needed, chooses the handler, and requests threaded IRQs.

Handlers resume the function device when appropriate, process their control, and put runtime PM. Function-status handling reads Entity 0 Function Status, logs notable bits, and clears handled status. Jack, HID, and FDL handlers delegate to their respective support files. Cleanup frees all IRQs associated with a function and releases allocated interrupt names.

## Dependencies
The file depends on regmap IRQ support, SoundWire SDCA SCP registers, runtime PM, SDCA parser metadata, FDL/HID/jack/UMP support, and ASoC component types. The FDL handler has special PM behavior during system resume, where it avoids waiting on runtime PM.

## Integration Points
The SDCA class parent allocates the shared IRQ chip. Class-function boot calls early population for FDL, component probe calls full population, suspend disables function IRQs, and resume reenables early then normal IRQ classes around FDL sync. Jack and HID reports are surfaced through ASoC jack and HID subsystems.

## Risks
Interrupt positions are firmware-described; invalid or duplicate positions are rejected or skipped. Early and normal population both may encounter FDL current-owner controls, so the code skips already-requested IRQs. Error handling during populate can leave earlier IRQs requested until cleanup paths run.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDCA_IRQ`, `REGMAP_IRQ`, and optional jack/HID/FDL features. Runtime signals include regmap IRQ chip registration, requested IRQ debug logs, function-status clearing, detected-mode jack reports, HID input reports, FDL progress, and clean IRQ disable/free during suspend/remove.
