# Research: sources/linux/sound/soc/intel/boards/sof_cs42l42.c

## Purpose
This SOF machine driver supports Cirrus CS42L42 headset codec boards with optional MAX98357A/MAX98360A speaker amps, DMIC, HDMI, and BT offload links.

## Important APIs and Data Structures
The driver uses common `sof_card_private` context and `sof_intel_board_set_dai_link()` link generation. `sof_cs42l42_init()` creates a headset jack with four buttons and attaches it to the codec component. `sof_cs42l42_hw_params()` sets codec sysclk from topology BCLK. `cs42l42_component` identifies the headset codec DAI.

## Control Flow
Probe reads platform ID driver data into the quirk, creates a common context, applies GLK-specific DMIC/link-order changes, detects iDisp codec presence, builds links, fills the headset codec link and optional amp link, fixes platform names, stores context, and registers the card. Late probe delegates HDMI control setup to the common board helper.

## Dependencies
It depends on ASoC, CS42L42 binding definitions, Intel SoC quirk helpers, `sof_board_helpers`, and Maxim amplifier helpers. Codec and amp types are detected from ACPI common helpers through the shared context.

## Integration Points
Platform IDs such as `glk_cs4242_mx98357a`, `jsl_cs4242_mx98360a`, and `*_cs42l42_def` encode SSP ports and BT/HDMI capabilities. Generated codec and amp links are completed with codec-specific component arrays and ops.

## Risks
The static component name `i2c-10134242:00` must match ACPI enumeration. Unsupported amp types fail probe. GLK uses a custom link order; topology must match that order. Jack button mapping is hard-coded to Google reference semantics.

## Test and Build Signals
Build requires CS42L42 and Maxim helper support plus the SOF board-helper namespace. Runtime signals include headset jack registration, sysclk setup from BCLK, correct optional amp routing, HDMI controls when iDisp is present, and successful board ID matching.
