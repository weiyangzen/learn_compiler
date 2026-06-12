# Research: sources/linux/drivers/gpu/drm/bridge/ti-tpd12s015.c

## Purpose
This platform driver models the TI TPD12S015 HDMI level shifter and ESD protection chip as a DRM bridge. It controls level-shifter/output-enable GPIOs and reports HDMI hotplug state from a GPIO, optionally with IRQ-driven HPD notifications.

## Important APIs/Data Structures
- `struct tpd12s015_device` contains the embedded bridge, control GPIOs `ct_cp_hpd_gpio` and `ls_oe_gpio`, required `hpd_gpio`, and optional IRQ number.
- `tpd12s015_bridge_funcs` provides attach, detach, detect, HPD enable, and HPD disable callbacks.
- `tpd12s015_hpd_isr()` reports hotplug changes through `drm_bridge_hpd_notify()`.

## Control Flow
Probe allocates the bridge, marks it as HDMI-A, enables detect support, resolves the next bridge from port 1, obtains GPIO indexes 0 and 1 as optional low outputs and index 2 as required HPD input, and requests a threaded IRQ if the HPD GPIO maps to one. Attach requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, attaches the downstream bridge, enables the level shifter, and waits 300-1000 microseconds for the converter. Detach disables the level shifter. HPD enable/disable toggles `ct_cp_hpd_gpio`; detect reads `hpd_gpio`.

## Dependencies
The file depends on platform device matching for `ti,tpd12s015`, DT graph helpers, GPIO descriptors, IRQ support, and DRM bridge APIs. The downstream HDMI bridge/panel must be reachable on graph port 1.

## Integration Points
It is an intermediate HDMI bridge that supplies detect and optional HPD operations to the DRM bridge chain while delegating display protocol handling to the next bridge. GPIO indexes in DT form the hardware control ABI.

## Risks
Attach rejects callers that want this bridge to create a connector, so integration must use bridge-chain connector handling. The HPD GPIO is mandatory, while the control GPIOs are optional; missing or misordered GPIOs can silently remove control functionality or invert behavior at the board level. If the HPD GPIO has no IRQ, the bridge still detects state but cannot provide HPD events.

## Test/Build Signals
Build coverage needs DRM bridge, platform bus, GPIO, IRQ, and OF graph support. Runtime signals include successful downstream bridge lookup, HPD detect transitions from GPIO state, IRQ-triggered `drm_bridge_hpd_notify()`, and no attach failure from missing `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
