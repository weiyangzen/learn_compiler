# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_connector.c

## Purpose
Implements DRM connector creation, detection, properties, mode enumeration/validation, hotplug handling, DP AUX transfer, and legacy/atomic property plumbing for Nouveau display outputs.

## Important APIs/Data Structures
Exports property helpers, `nouveau_conn_native_mode`, `find_encoder`, `nouveau_connector_hpd`, and `nouveau_connector_create`. Important state lives in `struct nouveau_connector` and `struct nouveau_conn_atom` from the header. Module parameters include `tv_disable`, `ignorelid`, `duallink`, and `hdmimhz`.

## Control Flow
Connector creation maps nvif or VBIOS DCB connector types to DRM connector types, initializes DRM connector funcs, DP AUX where needed, hotplug/IRQ events, default properties, CEC, and registration. Detection runtime-resumes the device, probes DP through `nouveau_dp_detect`, uses nvif output detect or I2C DDC, falls back to OpenFirmware/ACPI/VBIOS panel data for LVDS, and updates EDID and detected encoder. Mode collection adds EDID or native panel modes, scaler modes, and TV modes. Mode validation applies LVDS panel limits, TMDS/HDMI bandwidth, analog max frequency, TV helper validation, or DP validation.

## Dependencies
Depends on DRM connector/EDID/atomic/probe helpers, pm_runtime, VGA switcheroo, ACPI lid/EDID helpers, Nouveau BIOS/DCB, display, encoder, CRTC, DP support, nvif connector/output events, and backlight hooks.

## Integration Points
`nouveau_display_create` creates connector properties and generation-specific display backends that call `nouveau_connector_create`. `nouveau_dp.c` handles DP-specific detection, IRQ service, and mode validation. Hotplug events are queued into `nouveau_display_hpd_work`.

## Risks
Detection mixes runtime PM, poll worker restrictions, DDC switcheroo locking, DP AUX power, and encoder selection. DVI-I encoder override depends on EDID digital/analog bits. Non-atomic property updates reprogram the current CRTC mode immediately. There is duplicated `.force = nouveau_connector_force` in the connector funcs initializer, which is harmless in C only if accepted by compiler settings but should be watched.

## Test/Build Signals
Build with ACPI/backlight/debug combinations and DP MST. Runtime checks include hotplug on HPD and polled connectors, LVDS/eDP panel detection without EDID, DVI-I analog/digital selection, HDMI clock limits, property get/set, DP AUX transfer, and CEC registration.
