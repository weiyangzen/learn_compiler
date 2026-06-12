# Research: sources/linux/drivers/gpu/drm/bridge/nxp-ptn3460.c

## Purpose
This file implements the NXP PTN3460 eDP-to-LVDS bridge driver. It controls powerdown/reset GPIOs, selects built-in EDID emulation, reads EDID over I2C, optionally creates an LVDS connector, and forwards the bridge chain to a downstream panel bridge.

## Important APIs/Data Structures
- `struct ptn3460_bridge` stores connector, I2C client, DRM bridge, downstream panel bridge, powerdown/reset GPIOs, EDID emulation selector, and enable state.
- Low-level I2C helpers `ptn3460_read_bytes()` and `ptn3460_write_byte()` access chip registers.
- `ptn3460_bridge_funcs` implements pre-enable, disable, attach, and bridge EDID read.
- Connector helper functions provide legacy `get_modes` through the same EDID path when the driver creates a connector.

## Control Flow
Probe allocates bridge state, finds the downstream panel bridge on graph port 0, acquires `powerdown` and `reset` GPIOs, reads the required `edid-emulation` DT property, advertises bridge EDID ops and LVDS type, registers the bridge, and stores client data.

Pre-enable deasserts powerdown, pulses reset, waits 90 ms for the chip to become reliable, selects the configured EDID image into SRAM, enables EDID emulation, and marks the chip enabled. Disable asserts reset/powerdown and clears enabled state. EDID read temporarily powers the bridge if necessary, reads one EDID block from address 0, wraps it in `drm_edid`, and powers back down if it was off. Attach always attaches the panel bridge with no connector and then optionally creates its own LVDS connector.

## Dependencies
- Kernel subsystems: I2C, GPIO, DRM bridge/connector/EDID helpers, OF graph, DRM panel bridge.
- Device tree requires downstream bridge/panel on port 0 and an `edid-emulation` property.
- Kconfig symbol is `CONFIG_DRM_NXP_PTN3460`; Makefile target is `nxp-ptn3460.o`.

## Integration Points
- Upstream encoder attaches this bridge; downstream panel bridge receives the actual panel lifecycle.
- Connector creation is optional based on attach flags, but bridge-level EDID is always advertised.
- EDID emulation selection configures what the chip presents on its LVDS/eDP side.

## Risks
- Only `EDID_LENGTH` bytes are read; extension block support is absent.
- GPIO calls use non-cansleep variants even though GPIO providers could sleep on some systems.
- The 90 ms startup delay is mandatory due to false HPD behavior, making EDID reads from a powered-off state relatively slow.
- `ptn3460_bridge_attach()` calls `drm_connector_register()` directly after init, which may be sensitive to DRM device registration timing.

## Test/Build Signals
- Build with `CONFIG_DRM_NXP_PTN3460`, I2C, GPIO, DRM bridge, panel bridge, EDID, and OF graph support.
- Probe tests should cover missing GPIOs, missing `edid-emulation`, panel bridge deferral, and I2C transfer failures.
- Runtime tests should validate pre-enable idempotence, temporary EDID power-on/off, connector mode probing, and LVDS connector attach.
