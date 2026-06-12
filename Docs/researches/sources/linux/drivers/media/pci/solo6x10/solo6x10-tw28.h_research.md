# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-tw28.h

## Purpose
This header declares the Techwell decoder integration API and defines register-address macros for TW2815 and TW286x chips used by the SOLO6x10 driver.

## Important APIs and Data Structures
Chip addressing is defined by `TW_NUM_CHIP`, `TW_BASE_ADDR`, and `TW_CHIP_OFFSET_ADDR(n)`. TW2815 register macros cover A/V status, hue, saturation, contrast, brightness, output volume, and input gain. TW286x macros cover the corresponding status/control registers plus separate U/V saturation and sharpness.

The public function declarations are `solo_tw28_init()`, `tw28_set_ctrl_val()`, `tw28_get_ctrl_val()`, `tw28_has_sharpness()`, `tw28_get_audio_gain()`, `tw28_set_audio_gain()`, and `tw28_get_video_status()`.

## Control Flow
The header has no control flow. It acts as the contract between the Techwell implementation, V4L2 display/encoder controls, and ALSA audio capture.

## Dependencies
It includes `solo6x10.h`, which gives access to `struct solo_dev` and V4L2 control IDs through the broader driver headers.

## Integration Points
`solo6x10-g723.c` uses audio gain declarations. `solo6x10-v4l2.c` and `solo6x10-v4l2-enc.c` use video status and V4L2 control declarations. `solo6x10-tw28.c` provides the definitions.

## Risks
Register-address macros encode two different Techwell register maps. Misusing TW2815 addresses on TW286x or vice versa would affect the wrong controls. Including the broad `solo6x10.h` from this header creates a tight dependency cycle, so changes to common types can impact every Techwell consumer.

## Test and Build Signals
Build signals are mostly type and prototype consistency. Runtime signals are supplied by consumers: Techwell detection, video status reporting, picture controls, sharpness availability, and audio gain changes.
