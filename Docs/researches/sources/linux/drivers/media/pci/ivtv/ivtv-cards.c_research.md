# Research: sources/linux/drivers/media/pci/ivtv/ivtv-cards.c

## Purpose
`ivtv-cards.c` is the static board database and V4L2 enumeration helper for the ivtv CX23415/CX23416 PCI driver. It describes supported capture and output cards, their PCI subsystem IDs, tuner address lists, input/output routing, GPIO wiring, hardware subdevices, tuner choices, and comments for unsupported or partially supported boards. Runtime probe code in `ivtv-driver.c` uses this table to select `itv->card`, then downstream routing, I2C registration, GPIO setup, stream registration, and ioctl enumeration derive behavior from that selected card definition.

## Important APIs/Data Structures
- `ivtv_card_list[]` orders all supported `struct ivtv_card` objects. Public card IDs in `ivtv-cards.h` depend on this order, and variant cards with shared PCI IDs are intentionally last.
- `ivtv_get_card(u16 index)` returns a card descriptor or `NULL` when the index is outside `ivtv_card_list`.
- `ivtv_get_input()`, `ivtv_get_output()`, `ivtv_get_audio_input()`, and `ivtv_get_audio_output()` translate a selected card descriptor into V4L2 `struct v4l2_input`, `struct v4l2_output`, `struct v4l2_audio`, and `struct v4l2_audioout`.
- Static `struct ivtv_card_tuner_i2c` values (`ivtv_i2c_std`, `ivtv_i2c_radio`, `ivtv_i2c_tda8290`) provide tuner, radio, and demodulator I2C probe address lists used by `ivtv_i2c_register()`.
- Static `struct ivtv_card_pci_info` arrays map CX23415/CX23416 device IDs plus subsystem vendor/device IDs to card types for non-Hauppauge autodetection.
- Per-card `hw_video`, `hw_audio`, `hw_audio_ctrl`, `hw_muxer`, and `hw_all` bitmasks select which V4L2 subdevices the driver should register and call.

## Control Flow
Most of the file is declarative table initialization. During PCI probe, `ivtv_process_options()` first tries user-specified `cardtype`, Hauppauge special detection, then scans `ivtv_get_card()` and each card's `pci_list` to find a matching card. Hauppauge cards later may be refined from EEPROM in `ivtv_process_eeprom()`. After selection, helper functions enumerate V4L2 inputs and outputs by indexing the selected `itv->card` arrays and returning `-EINVAL` for out-of-range indices.

## Dependencies
The file depends on `ivtv-driver.h`, `ivtv-cards.h`, and `ivtv-i2c.h`, plus media headers for chip-specific routing constants: MSP3400, M52790, WM8775, CS53L32A, CX25840, and UPD64031A. It depends heavily on V4L2 standard and capability constants, tuner IDs, I2C address sentinels, and hardware bit definitions from `ivtv-cards.h`.

## Integration Points
- `ivtv-driver.c` consumes card descriptors for autodetection, capability setup, input counts, tuner selection, default standards, GPIO initialization, and subdevice loading.
- `ivtv-i2c.c` uses `card_i2c` and `hw_all` to instantiate subdevices.
- `ivtv-gpio.c` interprets the GPIO masks and values embedded in each card descriptor.
- Routing/ioctl code uses video/audio input arrays and output arrays through the public helper functions.
- Firmware and stream setup indirectly depend on card capabilities such as `IVTV_CAP_DECODER`.

## Risks
The table order is ABI-like inside the driver because module parameter card numbers and variant IDs depend on it. Incorrect `hw_all` bits can cause missing or wrong subdevice registration. Incorrect GPIO masks can mute audio, select the wrong input, or reset the wrong tuner pin. Incorrect tuner or I2C address data can make autodetection fail or collide with IR devices. The helper functions assume `video_type` and `audio_type` values index fixed string arrays, so malformed card definitions can produce invalid indexing.

## Test/Build Signals
Build coverage should catch missing constants, incompatible struct initializers, and declaration mismatches with `ivtv-cards.h`. Runtime signals are PCI probe logs such as card autodetection messages, successful I2C subdevice registration, V4L2 enumeration of inputs/outputs, tuner availability, and correct audio/video routing on each supported board. Regression tests are mostly hardware-driven because the file encodes board-specific wiring.
