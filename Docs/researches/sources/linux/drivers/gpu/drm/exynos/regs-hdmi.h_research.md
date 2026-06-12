# Research: sources/linux/drivers/gpu/drm/exynos/regs-hdmi.h

## Purpose
`regs-hdmi.h` defines Samsung Exynos HDMI controller register offsets and bitfields for HDMI 1.3, HDMI 1.4, I2S audio, infoframes, timing generator, PHY control, HPD, and packet transmission.

## Important APIs and Data Structures
- Address-space helpers `HDMI_CTRL_BASE(x)`, `HDMI_CORE_BASE(x)`, `HDMI_I2S_BASE(x)`, and `HDMI_TG_BASE(x)` group control, core, audio, and timing-generator registers.
- Register macros include HDMI core control, PHY reset/status, mode select, timing generator geometry, AVI/audio/vendor infoframe headers/data, ACR, I2S mux/clock/status, and HDMI 1.4 timing fields.
- Bit macros encode HDMI/DVI mode, audio sample packet enable, timing-generator enable, field/interlace mode, infoframe transmission cadence, I2S format, and PHY power/reset state.

## Control Flow
There is no runtime control flow. `exynos_hdmi.c` uses the register IDs through a mapping layer that can translate common logical IDs to generation-specific offsets before read/write operations.

## Dependencies
The header depends on Exynos HDMI driver code to perform MMIO writes and to select the correct HDMI hardware generation. Some macros are meaningful only for HDMI 1.3 or only for HDMI 1.4-era controllers.

## Integration Points
This file is the hardware register contract for HDMI mode programming, audio setup, infoframe emission, PHY management, and hotplug status. The HDMI driver combines these macros with DRM display modes, EDID-derived HDMI/DVI state, and HDMI codec parameters.

## Risks
Generation-specific register overlap is a major risk: using a 1.3 timing macro on 1.4 hardware, or vice versa, can corrupt unrelated state. Multi-byte register writes in the HDMI driver rely on consecutive offsets spaced by four bytes. Audio and infoframe register layouts must match the packed buffer sizes from HDMI helpers.

## Test and Build Signals
Compile-time usage is in the Exynos HDMI driver. Runtime signals include stable PHY lock, accepted video modes, correct interlace/progressive timing, HDMI versus DVI behavior, valid audio playback, infoframe correctness, and HPD/CEC behavior.
