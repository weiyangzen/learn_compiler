# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/i2c/base.c

## Purpose
Implements the core Nouveau I2C subdev: BIOS-driven discovery of pads, buses, AUX channels, external bridge devices, interrupt/event routing, and lifecycle management.

## Important APIs/Data Structures
Exports `nvkm_i2c_bus_find`, `nvkm_i2c_aux_find`, and `nvkm_i2c_new_`. Internal hooks include `nvkm_i2c_preinit`, `nvkm_i2c_init`, `nvkm_i2c_fini`, `nvkm_i2c_dtor`, and `nvkm_i2c_intr`. It maintains `i2c->pad`, `i2c->bus`, `i2c->aux`, and `i2c->event`.

## Control Flow
Construction parses BIOS DCB I2C entries, creates shared or per-CCB pads, instantiates buses/AUX channels based on entry type, then parses output records for external devices such as ANX9805. Preinit initializes pads and buses early for VBIOS scripts; init adds AUX setup; fini tears down AUX, buses, pads, and IRQ masks. Interrupt handling reads AUX status masks and notifies per-AUX events.

## Dependencies
Depends on local pad/bus/AUX headers, BIOS DCB/I2C/output parsers, option handling, and the `nvkm_event` framework.

## Integration Points
This is the central I2C integration point for display probing, EDID reads, DP AUX, hotplug events, and external encoder discovery.

## Risks
BIOS parsing is tolerant but failures can silently ignore CCB entries. Shared-pad reuse must be correct to avoid duplicate hardware ownership. Interrupt masks must match AUX IDs or hotplug notifications will be lost.

## Test/Build Signals
Build signals are all generation constructors linking. Runtime signals include discovered buses/AUX channels in debug logs, registered event IDs, working EDID/DPCD reads, and HPD plug/unplug events.
