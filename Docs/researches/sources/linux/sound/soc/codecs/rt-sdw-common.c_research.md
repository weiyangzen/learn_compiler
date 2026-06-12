# Research: sources/linux/sound/soc/codecs/rt-sdw-common.c

## Purpose
`rt-sdw-common.c` provides shared helper functions for Realtek SoundWire/SDCA codec drivers. It wraps Realtek-defined indexed register access, decodes SDCA HID button reports into ALSA jack button bits, detects headset type from SDCA jack controls, and reads/acknowledges SDCA HID button messages.

## Important APIs/Data Structures
The exported APIs are `rt_sdca_index_write()`, `rt_sdca_index_read()`, `rt_sdca_index_update_bits()`, `rt_sdca_btn_type()`, `rt_sdca_headset_detect()`, and `rt_sdca_button_detect()`. Indexed register helpers encode a Realtek node ID as `(nid << 20) | reg`. Jack and button helpers return ALSA `SND_JACK_HEADPHONE`, `SND_JACK_HEADSET`, and `SND_JACK_BTN_*` bits. The SDCA selector/control constants are declared in `rt-sdw-common.h`.

## Control Flow
The index helpers compute the encoded address and call regmap write/read; update-bits reads the current value, applies `set_mask_bits()`, and writes it back. `rt_sdca_btn_type()` ORs the low and high nibbles of two UMP payload bytes, then maps bit positions to ALSA button numbers. `rt_sdca_headset_detect()` reads SDCA detected mode, maps `0x03` to headphone and `0x05` to headset, writes the same value to selected mode when nonzero, and returns either jack bits or a negative I/O error.

`rt_sdca_button_detect()` checks HID current owner, returns no event if the device still owns the message, reads the HID message offset, reads three bytes from the HID buffer, validates the report ID, decodes the two payload bytes with `rt_sdca_btn_type()`, and returns ownership to the device when the host had taken ownership.

## Dependencies
The file depends on regmap, bit operations, SoundWire SDCA register address macros from `<linux/soundwire/sdw_registers.h>`, ALSA jack bit definitions, module exports, and constants from `rt-sdw-common.h`.

## Integration Points
Realtek SDCA SoundWire codec drivers call these helpers from interrupt handlers, jack-detection workers, control handlers, and vendor-register setup paths. The functions are exported with `EXPORT_SYMBOL_GPL`, so codec-specific modules can share one implementation for SDCA indexed access and HID button parsing.

## Risks
`rt_sdca_index_update_bits()` performs a read-modify-write without locking beyond whatever regmap provides, so concurrent updates to the same vendor register can race. `rt_sdca_button_detect()` suppresses I/O errors by returning zero in some paths, making button read failures indistinguishable from no button event. Button decoding ORs all nibbles together, so simultaneous or malformed bits collapse into the same button mask. Headset detection recognizes only modes `0x03` and `0x05`; new SDCA modes return no jack type.

## Test/Build Signals
Build should resolve SDCA register macros, ALSA jack constants, regmap, and GPL exports. Runtime tests should verify indexed read/write addresses, update-bits masking, headphone and headset mode detection, selected-mode writes, HID ownership handoff, report-ID filtering, and button mapping for all four supported button bits.
