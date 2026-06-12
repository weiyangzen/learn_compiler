# Research: sources/linux/sound/hda/codecs/hdmi/Kconfig

## Purpose

This Kconfig file defines the configuration menu for HD-audio HDMI and DisplayPort codec support. It exposes a top-level HDMI codec option and per-vendor/per-implementation codec driver options for generic HDMI/DP, simple HDMI/DP, Intel, AMD/ATI, Nvidia, legacy Nvidia MCP, and Nvidia Tegra.

## Important APIs and Data Structures

Kconfig symbols are the important interface:

- `SND_HDA_CODEC_HDMI` is a `menuconfig` tristate that gates all HDMI/DisplayPort HD-audio codec driver choices.
- `SND_HDA_CODEC_HDMI_GENERIC` builds the generic HDMI/DisplayPort codec support and selects `SND_DYNAMIC_MINORS` and `SND_PCM_ELD`.
- `SND_HDA_CODEC_HDMI_SIMPLE` builds the simple HDMI/DisplayPort codec support for VIA and other simple codecs.
- `SND_HDA_CODEC_HDMI_INTEL` selects the generic HDMI implementation for Intel graphics HDMI/DP audio.
- `SND_HDA_INTEL_HDMI_SILENT_STREAM` enables the Intel HDMI Keep Alive / Silent Stream behavior when Intel HDMI support is present.
- `SND_HDA_CODEC_HDMI_ATI` selects the generic HDMI implementation for AMD/ATI graphics HDMI/DP audio.
- `SND_HDA_CODEC_HDMI_NVIDIA` selects the generic HDMI implementation for recent Nvidia graphics.
- `SND_HDA_CODEC_HDMI_NVIDIA_MCP` selects the simple HDMI implementation for legacy Nvidia MCP graphics.
- `SND_HDA_CODEC_HDMI_TEGRA` selects the generic HDMI implementation for Nvidia Tegra.

Each codec-driver option is tristate where applicable and defaults to `y` inside the top-level HDMI menu. Most individual prompts are shown only when `EXPERT` is enabled, allowing normal configurations to enable the family as a whole.

## Control Flow

Configuration starts with `SND_HDA_CODEC_HDMI`. If it is disabled, none of the nested HDMI codec choices are active. If enabled, default `y` selections include the generic, simple, Intel, AMD/ATI, Nvidia, legacy Nvidia MCP, and Tegra HDMI codec support unless the user or distribution configuration changes them.

Vendor options select their required implementation layer. Intel, AMD/ATI, recent Nvidia, and Tegra select `SND_HDA_CODEC_HDMI_GENERIC`; legacy Nvidia MCP selects `SND_HDA_CODEC_HDMI_SIMPLE`. Generic HDMI support also selects `SND_DYNAMIC_MINORS` to support multiple streams for DisplayPort MST and selects `SND_PCM_ELD` for ELD parsing support.

The silent-stream boolean is a subordinate Intel-only option. It depends on `SND_HDA_CODEC_HDMI_INTEL` and changes runtime behavior by keeping a silent HDMI/DP stream active on capable hardware.

## Dependencies

This file depends on the surrounding ALSA HDA Kconfig context to define the parent HDA codec infrastructure, `EXPERT`, `SND_DYNAMIC_MINORS`, and `SND_PCM_ELD`. The symbols defined here are consumed by the HDMI codec `Makefile` to decide which modules or built-in objects are compiled.

## Integration Points

The direct integration point is `sources/linux/sound/hda/codecs/hdmi/Makefile`, which maps these symbols to objects such as `snd-hda-codec-hdmi.o`, `snd-hda-codec-atihdmi.o`, and vendor-specific modules.

The Kconfig selections also coordinate feature dependencies. Generic HDMI requires dynamic PCM minors and ELD support, and vendor drivers select the generic or simple core rather than duplicating those dependencies in each implementation.

## Risks

The help text contains a typo, "DislayPort", but it does not affect behavior. More significant risks are dependency drift: if a vendor driver starts requiring a new shared helper but the Kconfig symbol does not select it, builds can fail or runtime functionality can be missing.

Defaulting many nested drivers to `y` means enabling the top-level HDMI support can compile broad vendor coverage. This is convenient for distribution kernels but may surprise minimal configurations unless `EXPERT` is used to tune individual codec drivers.

Silent Stream can improve startup latency for receivers but may increase power consumption because transmitter and receiver resources remain active.

## Test and Build Signals

Build validation should include combinations where `SND_HDA_CODEC_HDMI` is disabled, built-in, and modular. Vendor-symbol combinations should verify that selected generic or simple support is also built and that the Makefile receives the expected `CONFIG_*` values.

Runtime validation is symbol-specific: generic and vendor HDMI codecs should register only when configured, DisplayPort MST should have dynamic minors available when generic HDMI is enabled, ELD-dependent paths should have `SND_PCM_ELD`, and Intel Silent Stream behavior should be present only when `SND_HDA_INTEL_HDMI_SILENT_STREAM` is enabled.
