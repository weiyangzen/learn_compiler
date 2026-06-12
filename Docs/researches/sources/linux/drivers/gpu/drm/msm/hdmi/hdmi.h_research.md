# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi.h

## Purpose

This header defines the internal MSM HDMI driver contract. It describes the HDMI controller state, platform power configuration, DRM bridge wrapper, HDMI PHY configuration/state, register access helpers, and prototypes for bridge, audio, DDC/I2C, HPD, PHY, PLL, and optional HDCP submodules.

## Important APIs/Data Structures

- `struct hdmi_audio` tracks audio enablement, sample rate, and channel count.
- `struct hdmi` is the central controller state with DRM/platform devices, platform config, audio/video state, MMIO/QFPROM pointers, power regulators/clocks, HPD GPIO, PHY, DDC adapter, connector, bridge, optional downstream bridge, encoder, IRQ, workqueue, HDCP controller, and `reg_lock`.
- `struct hdmi_platform_config` lists power regulator and clock names for compatible families.
- `struct hdmi_bridge` embeds `struct drm_bridge`, points to `struct hdmi`, and owns hotplug work.
- `enum hdmi_phy_type`, `struct hdmi_phy_cfg`, and `struct hdmi_phy` describe PHY variants, power callbacks, resources, and state.
- Inline helpers `hdmi_read()`, `hdmi_write()`, `hdmi_qfprom_read()`, `hdmi_phy_read()`, and `hdmi_phy_write()` wrap MMIO access.
- Prototypes expose bridge init/detect/HPD, audio prepare/shutdown/update, DDC I2C, PHY resource/power, PLL init, and optional HDCP functions.

## Control Flow

The header has no executable flow, but it shapes all HDMI submodule interaction. `hdmi.c` fills `struct hdmi`, `hdmi_bridge.c` drives modeset/HPD/infoframes through it, `hdmi_audio.c` updates audio registers and HDMI infoframes, PHY modules fill `struct hdmi_phy`, and optional HDCP calls become no-ops when the config option is disabled.

## Dependencies

The header depends on Linux I2C, clocks, platform devices, regulators, GPIO descriptors, HDMI definitions, DRM bridge APIs, MSM DRM private definitions, and generated HDMI register definitions from `hdmi.xml.h`. HDMI codec parameter types are forward-declared to avoid broader includes.

## Integration Points

Every listed HDMI source file includes this header. It is the shared ABI between the platform driver, bridge implementation, audio callbacks, DDC/HPD/HDCP helpers, and PHY/PLL drivers. Register access helpers are used throughout to keep MMIO access consistent.

## Risks

Because `struct hdmi` is shared broadly, field semantics such as `power_on`, `hpd_enabled`, `pixclock`, and `reg_lock` must remain consistent across bridge, HPD, audio, and IRQ paths. Conditional HDCP and common-clock stubs must match callers' expectations. Changing register helper behavior or PHY cfg shape can break several submodules at once.

## Test/Build Signals

Build signals include successful compilation with `CONFIG_COMMON_CLK` enabled and disabled, and with optional HDCP enabled and disabled. Runtime signals are indirect: bridge/audio/HPD/PHY modules must agree on shared state, MMIO access must hit mapped resources, and PHY/PLL callbacks must be present for the selected compatible.
