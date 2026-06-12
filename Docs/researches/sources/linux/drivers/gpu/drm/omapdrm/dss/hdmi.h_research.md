# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi.h

## Purpose

`hdmi.h` is the private common HDMI header for OMAP DSS HDMI implementations. It defines HDMI wrapper, PLL, and PHY register offsets; HDMI IRQ bits; HDMI video/audio enums and configuration structures; low-level register helpers; wrapper/PLL/PHY/audio function prototypes; and `struct omap_hdmi`, the main HDMI driver state used by `hdmi4.c` and helper modules.

## Important APIs/Data Structures

- Register constants cover HDMI WP, PLLCTRL, and TXPHY register blocks.
- IRQ masks describe wrapper/core, OCP timeout, audio FIFO, video, HPD/link, and PLL events.
- Video structures include `struct hdmi_video_format` and `struct hdmi_config`.
- Audio structures include FIFO/DMA format descriptors, core I2S/audio configuration, and audio clock regeneration options.
- Hardware block state structures include `struct hdmi_wp_data`, `struct hdmi_pll_data`, `struct hdmi_phy_data`, and `struct hdmi_core_data`.
- `struct omap_hdmi` aggregates locks, platform/DSS pointers, wrapper/PLL/PHY/core state, current video config, regulator, DRM/omapdss output state, audio platform device/callbacks, and audio/display state flags.
- Inline `hdmi_write_reg()`, `hdmi_read_reg()`, `REG_FLD_MOD`, `REG_GET`, and `hdmi_wait_for_bit_change()` centralize register access and polling.

## Control Flow

This header does not own runtime flow. It provides the shared structures and prototypes used by HDMI wrapper, PLL, PHY, core, CEC, and `hdmi4.c` probe/bridge/audio paths. The inline polling helper is used by DDC and other register transactions to wait for bitfield changes.

## Dependencies

- Linux delay, IO, platform, and HDMI infoframe headers.
- OMAP HDMI audio platform data from `sound/omap-hdmi-audio.h`.
- Linux CEC framework from `media/cec.h`.
- DRM bridge types from `drm/drm_bridge.h`.
- Local OMAP DSS declarations from `omapdss.h` and `dss.h`.

## Integration Points

- `hdmi4.c` owns `struct omap_hdmi` and calls wrapper/PLL/PHY/core/CEC helpers declared here.
- `hdmi4_core.c` consumes `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, and audio configuration structures.
- CEC stores a `cec_adapter` and wrapper pointer in `struct hdmi_core_data`.
- Audio registration passes `hdmi_wp_get_audio_dma_addr()` and `hdmi_audio_ops` to the `omap-hdmi-audio` platform device.

## Risks

- Register helpers use raw MMIO and rely on callers to hold the right runtime PM and power state.
- `hdmi_wait_for_bit_change()` spins with a fixed loop/udelay budget and returns the last bitfield value, so callers must interpret timeout correctly.
- `struct omap_hdmi` mixes bridge, audio, power, and hardware block state; lock discipline between `lock` and `audio_playing_lock` is important.
- Audio enums duplicate hardware-specific values and must stay aligned with wrapper/core programming expectations.

## Test/Build Signals

- Build HDMI4/HDMI5 configurations that include this header from wrapper, core, CEC, PHY, PLL, and main HDMI files.
- Runtime signals include successful wrapper/PLL/PHY/core init, bridge registration, EDID reads, audio platform device registration, and optional CEC adapter registration.
