# Research: sources/linux/sound/soc/intel/boards/sof_sdw_hdmi.c

## Purpose
This file provides HDMI helper callbacks for the generic Intel SOF SoundWire machine driver.

## Important APIs and Data Structures
It exports `sof_sdw_hdmi_init()` and `sof_sdw_hdmi_card_late_probe()`. Both use `asoc_sdw_mc_private`, embedded `intel_mc_ctx`, and `sof_hdmi_private` to store and consume the HDMI codec component pointer.

## Control Flow
The HDMI DAI link init callback stores the codec component from the runtime. Late probe returns immediately when no iDisp codec exists, validates that init captured a component, and calls `hda_dsp_hdmi_build_controls()`.

## Dependencies
It depends on ASoC, ACPI/SoundWire includes, `sof_sdw_common.h`, and `hda_dsp_common.h`.

## Integration Points
`sof_sdw.c` assigns `sof_sdw_hdmi_init()` to the first HDMI backend and calls `sof_sdw_hdmi_card_late_probe()` from its card late probe after SoundWire codec late setup.

## Risks
Late probe fails with `-EINVAL` if the HDMI backend init did not run before controls are built. The helper assumes the card drvdata is an `asoc_sdw_mc_private` with an `intel_mc_ctx` private pointer.

## Test and Build Signals
Build requires HDA DSP common support. Runtime signals include successful HDMI control creation on SoundWire cards with iDisp and no failure on cards that use dummy HDMI codecs.
