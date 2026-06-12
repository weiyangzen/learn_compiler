# Research: sources/linux/sound/soc/meson/Kconfig

## Purpose
This Kconfig file defines the build-time configuration menu for Amlogic Meson ASoC support. It exposes user-selectable AIU, AXG, G12A, GX, SPDIF, PDM, TDM, card, codec-glue, and DAC options and expresses internal dependency/select/imply relationships between the Meson audio drivers.

## Important APIs and Data Structures
The entries are Kconfig symbols rather than C APIs. Key symbols include `SND_MESON_AIU`, `SND_MESON_AXG_FIFO`, `SND_MESON_AXG_FRDDR`, `SND_MESON_AXG_TODDR`, `SND_MESON_AXG_TDM_FORMATTER`, `SND_MESON_AXG_TDM_INTERFACE`, `SND_MESON_AXG_TDMIN`, `SND_MESON_AXG_TDMOUT`, `SND_MESON_AXG_SOUND_CARD`, `SND_MESON_AXG_SPDIFOUT`, `SND_MESON_AXG_SPDIFIN`, `SND_MESON_AXG_PDM`, `SND_MESON_CARD_UTILS`, `SND_MESON_CODEC_GLUE`, `SND_MESON_GX_SOUND_CARD`, `SND_MESON_G12A_TOACODEC`, `SND_MESON_G12A_TOHDMITX`, and `SND_SOC_MESON_T9015`.

## Control Flow
The menu is visible under `ARCH_MESON` or `COMPILE_TEST && COMMON_CLK`. User-selected symbols enable top-level modules; helper symbols are selected by their users. For example, AXG FRDDR selects the shared AXG FIFO support, TDMIN/TDMOUT select formatter and interface support, AXG sound-card support selects card utilities and implies common front ends/back ends, and AIU selects codec glue plus IEC958 PCM support.

## Dependencies
Dependencies include common kernel config facilities, `COMMON_CLK`, `REGMAP_MMIO`, reset/clock providers such as `COMMON_CLK_AXG_AUDIO` and `RESET_MESON_AUDIO_ARB`, ALSA facilities like `SND_PCM_IEC958` and `SND_DYNAMIC_MINORS`, optional HDMI codec support, and Meson DRM HDMI availability for HDMI-related implies.

## Integration Points
The symbols feed `sources/linux/sound/soc/meson/Makefile`, determining which Meson ASoC objects are built. They also define which DT-compatible platform drivers can probe in a given kernel image.

## Risks
Incorrect `select` relationships can create build failures by enabling code without required library support. Incorrect `imply` relationships can hide missing runtime drivers, especially for card drivers that need multiple CPU/backend/codec components. Helper symbols without prompts are intended to be pulled in by user-visible drivers; making them directly selectable would change configuration behavior.

## Test and Build Signals
Build signals include `allmodconfig`, Meson defconfig, and `COMPILE_TEST` builds resolving all selected dependencies. Runtime signals include expected modules being available for AIU/GX, AXG sound cards, SPDIF, PDM, TDM, G12A glue, and T9015 DAC configurations selected through this menu.
