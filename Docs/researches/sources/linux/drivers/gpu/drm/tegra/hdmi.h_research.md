# Research: sources/linux/drivers/gpu/drm/tegra/hdmi.h

## Purpose
`hdmi.h` defines Tegra HDMI and SOR register offsets and bitfield macros used by the HDMI driver to program video, audio, infoframes, HDCP-related registers, PLL/TMDS electrical settings, interrupts, and HDA integration.

## Important APIs/data structures
The header is macro-only. Major macro groups include SOR state and power sequencing, HDMI infoframe packet registers, generic/audio/AVI controls, ACR/N/CTS registers, TMDS PLL and lane drive settings, audio source and HDA scratch/presence registers, interrupt bits, and peak-current/fuse override fields.

## Control flow
No control flow is present. `hdmi.c` uses these definitions to build register values during encoder enable/disable, audio setup, interrupt handling, debugfs dumps, and TMDS configuration.

## Dependencies
The definitions are local to the Tegra HDMI hardware block and assume the register addressing convention used by `tegra_hdmi_readl()` and `tegra_hdmi_writel()`, where offsets are shifted by two to reach byte addresses.

## Integration points
`hdmi.c` consumes nearly all definitions. Debugfs register tables list many offsets directly. The HDA helper integration depends on scratch and presence macros, while DRM HDMI infoframe helpers feed packed bytes into the packet register definitions.

## Risks
Incorrect bitfield masks or offsets can break display bring-up or audio silently. Because the header contains many SoC-era electrical values and register families, future hardware support must avoid reusing incompatible fields. Register offsets are word offsets, not byte offsets, which is easy to misuse outside the existing accessors.

## Test/build signals
Build validation is through `hdmi.c`. Runtime validation includes successful HDMI modes at several pixel-clock ranges, working infoframes/audio, interrupt handling, and debugfs register dumps that match expected hardware state.
