# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.h

## Purpose

`hdmi4_cec.h` declares the OMAP4 HDMI CEC interface used by the HDMI4 driver and provides no-op stubs when CEC support is disabled. It isolates optional CEC support behind `CONFIG_OMAP4_DSS_HDMI_CEC`.

## Important APIs/Data Structures

- Forward declarations cover `struct hdmi_core_data`, `struct hdmi_wp_data`, and `struct platform_device`.
- Enabled builds expose `hdmi4_cec_set_phys_addr()`, `hdmi4_cec_irq()`, `hdmi4_cec_init()`, and `hdmi4_cec_uninit()`.
- Disabled builds provide inline no-op functions, with `hdmi4_cec_init()` returning success.

## Control Flow

This header has only compile-time control flow. When CEC is enabled, calls from `hdmi4.c` link to `hdmi4_cec.c`. When disabled, the same calls compile away and the HDMI driver proceeds without a CEC adapter.

## Dependencies

- Depends on the Kconfig symbol `CONFIG_OMAP4_DSS_HDMI_CEC`.
- Avoids heavy includes by using forward declarations only.

## Integration Points

- `hdmi4.c` includes this header for component bind/unbind, IRQ routing, HPD invalidation, and EDID-derived CEC physical-address updates.
- `hdmi4_cec.c` implements the enabled declarations.

## Risks

- Disabled stubs return success, so callers will not know CEC was omitted unless they inspect configuration.
- The API assumes `struct hdmi_core_data` contains any CEC adapter state needed by enabled builds.
- Any future API change must update both the enabled declarations and disabled inline stubs to preserve build coverage.

## Test/Build Signals

- Build both `CONFIG_OMAP4_DSS_HDMI_CEC=y` and disabled configurations.
- In disabled builds, HDMI probe/bind should succeed without creating a CEC adapter and CEC IRQ calls should be harmless no-ops.
- In enabled builds, linkage should include `hdmi4_cec.c` and runtime should register a CEC adapter.
