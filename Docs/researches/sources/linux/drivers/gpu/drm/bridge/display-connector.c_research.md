# Research: sources/linux/drivers/gpu/drm/bridge/display-connector.c

## Purpose

This file implements a generic DRM bridge for physical display connectors such as composite, DVI, HDMI, S-Video, VGA, and DisplayPort. It models connector type, HPD, DDC/EDID, power supplies, and bus-format passthrough without creating a connector itself.

## Important APIs/Data Structures

- `struct display_connector` embeds a DRM bridge and stores optional HPD GPIO/IRQ, power regulator, and DDC-enable GPIO.
- `display_connector_bridge_funcs` implements no-connector attach, detect, EDID read, input/output bus format negotiation, and atomic state helpers.
- `display_connector_detect()` uses HPD GPIO first, then DDC probing, then connector-type-specific fallback status.
- Bus-format helpers proxy to the previous bridge when available or return connector/fixed fallback formats.
- The OF match table maps connector compatibles to DRM connector types.

## Control Flow

- Probe allocates the bridge, determines the connector type from OF match data and connector properties, enables interlace and YCbCr 4:2:0 where appropriate, reads optional label, HPD GPIO/IRQ, DDC adapter, supplies, and DDC enable GPIO.
- If HPD IRQ setup succeeds, IRQs call `display_connector_hpd_irq()` to notify the bridge with current detection status.
- Probe enables connector power supply, sets bridge OF node and operation flags based on DDC/HPD support, then adds the bridge.
- Attach only succeeds when the caller passes `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, because the bridge represents a connector endpoint.
- Remove disables DDC enable, disables supply, removes the bridge, and releases the DDC adapter.

## Dependencies

- Platform device and OF match infrastructure.
- GPIO consumer, interrupt, regulator, I2C adapter, and media bus format APIs.
- DRM bridge, atomic helper, EDID, DDC probing, and connector type helpers.

## Integration Points

- Supported compatibles are `composite-video-connector`, `dvi-connector`, `hdmi-connector`, `svideo-connector`, `vga-connector`, and `dp-connector`.
- DVI uses `analog`/`digital` properties to choose DVI-A/DVI-D/DVI-I.
- HDMI requires a `type` property and may use `ddc-en` GPIO plus `hdmi-pwr` regulator.
- DP may use `dp-pwr` regulator, but detect through HPD GPIO is not enabled for DP because monitor detection requires DPCD.
- DDC is taken from `ddc-i2c-bus`.

## Risks

- The driver refuses connector creation; bridge chains not using `DRM_BRIDGE_ATTACH_NO_CONNECTOR` will fail attach.
- DDC probe failure means disconnected for HDMI/DVI but unknown for VGA, so detection semantics differ by connector type.
- Bus-format passthrough depends on the previous bridge implementing atomic format callbacks; fallback values may be too generic.
- Power supply is enabled at probe and disabled at remove rather than per modeset.
- DP detect support is intentionally limited because HPD alone is not sufficient for full DP detection.

## Test/Build Signals

- Probe should print connector type, label, DDC presence, HPD presence, and operation flags in debug logs.
- Tests should cover HDMI type parsing, DVI analog/digital combinations, missing DDC, HPD IRQ fallback to polling, and regulator/GPIO cleanup.
- EDID reads should work through the DDC adapter when present.
- Bridge chains should attach with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
