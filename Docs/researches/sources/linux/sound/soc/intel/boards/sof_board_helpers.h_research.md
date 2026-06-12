# Research: sources/linux/sound/soc/intel/boards/sof_board_helpers.h

## Purpose
This header defines the common board quirk encoding, link ordering macros, private context structures, and helper prototypes used by Intel SOF board drivers.

## Important APIs and Data Structures
Macros encode SSP ports for codec, amp, Bluetooth, HDMI capture masks, HDMI counts, BT offload presence, link order, and link IDs. `struct sof_da7219_private`, `struct sof_rt5682_private`, and `struct sof_card_private` carry shared card state. Exported prototypes create contexts, DAI links, and perform late HDMI probing.

## Control Flow
The header itself has no runtime control flow. Its macros are evaluated by board drivers to pack board-specific `driver_data`, and the implementation decodes those fields when constructing DAI links.

## Dependencies
It depends on ASoC, `sound/soc-acpi-intel-ssp-common.h` codec enums/detection, and `sof_hdmi_common.h`. Users must link with `sof_board_helpers.c`.

## Integration Points
Machine drivers include this header to declare board IDs, store card private data, request generated links, and customize link order/BE IDs for topology compatibility.

## Risks
Bitfield ownership is split between low driver-specific bits and common high bits; accidental overlap will silently corrupt decoded configuration. Link order and ID macros allow only seven entries and four-bit values, limiting expansion without ABI changes.

## Test and Build Signals
Compilation should catch missing prototype users, but bitfield misuse is mostly a runtime/topology issue. Useful signals are correct decoded debug output from `sof_intel_board_get_ctx()` and expected link counts in client drivers.
