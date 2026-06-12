# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_output_7a2000.c

## Purpose
Implements LS7A2000 output setup for HDMI/VGA-capable display pipes, including connectors, encoders, HDMI PHY/interface programming, AVI infoframes, hotplug detection, and HDMI debugfs register dumps.

## Important APIs/Data Structures
Key API is `ls7a2000_output_init()`. Static helpers include connector mode retrieval/detection, encoder reset, HDMI enable/disable, HDMI mode set, PHY PLL configuration, and AVI infoframe packing. Debugfs register arrays describe HDMI0/HDMI1 registers.

## Control Flow
Output init creates a TMDS encoder and HDMI-A connector for the pipe, attaches helpers, connects them, enables polling, and rejects interlace/doublescan. Encoder reset programs DVO and software-I2C mode and releases HDMI PHY reset. Atomic mode set configures HDMI PHY PLL from pixel clock and writes AVI infoframes. Atomic enable sets zone, PHY, and interface registers; disable clears enable bits.

## Dependencies
Depends on DRM atomic helpers, EDID/probe/debugfs helpers, HDMI infoframe APIs, central driver state, output header, and HDMI/DVO register definitions.

## Integration Points
Selected by LS7A2000 chip descriptor. It uses DDC adapters from `lsdc_i2c.c`, CRTC mode state from atomic commits, and per-pipe register helpers from `lsdc_drv.h`.

## Risks
Pipe 0 may represent HDMI and/or VGA but is always registered as HDMI-A. The HDMI1 AVI content0 register definition overlaps PHY calibration in `lsdc_regs.h`, so register programming depends on hardware definition correctness. PHY PLL lock waits have a fixed iteration limit and only log failure.

## Test/Build Signals
Build signal is successful KMS output registration for LS7A2000. Runtime signals include HPD detection, EDID modes, HDMI PLL lock logs, AVI infoframe update logs, and debugfs `regs` files per HDMI connector.
