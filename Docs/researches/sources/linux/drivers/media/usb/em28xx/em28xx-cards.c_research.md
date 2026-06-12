# Research: sources/linux/drivers/media/usb/em28xx/em28xx-cards.c

## Purpose

`em28xx-cards.c` is the USB probe, board database, and device lifecycle file for the em28xx driver family. It maps USB IDs and heuristic hashes to board definitions, applies board-specific GPIO/reset/clock setup, discovers endpoint capabilities, initializes core `struct em28xx` devices, registers I2C and media-controller resources, requests extension modules, and handles USB disconnect, suspend, and resume.

The file is also the main hardware knowledge repository for the driver. Most of its length is static board metadata and register sequences that describe tuner, demodulator, decoder, GPIO, LED, IR, input, and transport-stream capabilities for many Empia-based products.

## Important APIs and Data Structures

- Module parameters:
  - `tuner` overrides the board tuner type.
  - `disable_ir` suppresses infrared support.
  - `disable_usb_speed_check` allows operation below USB high speed.
  - `card[]` overrides detected board models per device slot.
  - `usb_xfer_mode` chooses automatic, isochronous-preferred, or bulk-preferred frame transfer.
- `em28xx_devused` is a bitmap allocating logical em28xx device numbers.
- `struct em28xx_hash_table` maps EEPROM or I2C-device-list hashes to board model and tuner type.
- Many `struct em28xx_reg_seq` arrays define board-specific GPIO/reset/mute/power sequences, terminated by a negative `sleep` sentinel.
- Button and LED arrays describe snapshot buttons and status/capture LEDs.
- `const struct em28xx_board em28xx_boards[]` is the central board table exported to other driver components.
- `struct usb_device_id em28xx_id_table[]` maps USB VID/PID pairs to default board IDs and is exported through `MODULE_DEVICE_TABLE`.
- `em28xx_tuner_callback()` is exported for tuner reset callbacks, currently handling XC2028/XC5000 reset through board tuner GPIO.
- `em28xx_setup_xc3028()` is exported to fill `struct xc2028_ctrl` with board-specific firmware and demodulator choices.
- `em28xx_usb_driver` binds the file's probe/disconnect/power-management callbacks to the USB core.

Key internal functions:

- `em28xx_set_xclk_i2c_speed()` and `em28xx_set_model()` copy board defaults into the device and program bridge clock/I2C speed.
- `em28xx_pre_card_setup()` performs early clock/GPIO/audio quirks before I2C probing.
- `em28xx_hint_board()` identifies generic-ID boards from EEPROM or I2C hashes.
- `em28xx_card_setup()` detects webcams, resolves generic boards, handles Hauppauge EEPROM data, applies tuner overrides, and builds `dev->amux_map`.
- `request_module_async()` initializes built-in extensions and requests V4L, ALSA, DVB, and RC modules as appropriate.
- `em28xx_init_dev()` initializes one `struct em28xx`, configures chip quirks, registers media/I2C resources, and runs card setup.
- `em28xx_check_usb_descriptor()` classifies endpoint descriptors into analog video, vendor audio, DVB TS1, DVB TS2, and transfer mode fields.
- `em28xx_usb_probe()` is the complete USB discovery and device creation path.
- `em28xx_usb_disconnect()` tears down extensions, resources, references, and dual-transport-stream secondary devices.

## Control Flow

USB matching starts with `em28xx_usb_probe()`. It reserves a logical device number, rejects pure USB Audio Class interfaces, allocates `struct em28xx`, allocates per-alternate isochronous packet-size storage, and scans all endpoint descriptors with `em28xx_check_usb_descriptor()`. Endpoint scanning sets flags for vendor audio, video, and DVB support while recording endpoint addresses, best isochronous alternate settings, and bulk availability.

Probe rejects devices that expose none of the expected em28xx endpoints. Unless overridden, it also rejects non-high-speed USB devices because video and digital TV bandwidth generally require 480 Mbps. It initializes core state such as model, interface number, audio-only status, video presence, primary TS identity, USB audio type, and transfer endpoints. The optional `card[n]` module parameter can override the default model from the USB ID table.

`em28xx_init_dev()` sets function pointers for core register I/O, copies board defaults, reads the chip ID, applies chip-specific quirks such as 16-bit EEPROM address width and `wait_after_write`, creates a media device, and then branches for audio-only devices. Audio-only devices run `em28xx_audio_setup()` and initialize extensions without registering video I2C resources. Normal devices run `em28xx_pre_card_setup()`, initialize the I2C bus lock, register bus 0 and optionally bus 1, then call `em28xx_card_setup()`.

`em28xx_card_setup()` first probes webcam sensors when applicable. Generic or ambiguous board models are resolved via `em28xx_hint_board()` using EEPROM hash first and I2C device-list hash second. Hauppauge boards parse EEPROM data through `tveeprom_hauppauge_analog()` to refine tuner and audio processor information. Some board cases apply extra register writes or repeat hinting for known shared USB IDs. After board setup, EEPROM data is freed, tuner override is applied, and a compact audio-mux map is generated from the board input definitions.

After initialization, probe chooses analog and DVB transfer modes based on endpoint availability, webcam status, built-in decoder status, and the `usb_xfer_mode` parameter. Dual-TS boards may create a secondary `struct em28xx` through `em28xx_duplicate_dev()`, initialize it, disable IR on the second tuner, assign TS2 endpoints, and program hardware for TS2 bulk or isochronous operation.

Finally, `request_modules()` schedules asynchronous extension initialization/requesting. Built-in extensions are initialized immediately by `em28xx_init_extension()`, and modular builds request `em28xx-v4l`, `snd-usb-audio`, `em28xx-alsa`, `em28xx-dvb`, or `em28xx-rc` depending on detected capabilities and board metadata. Media-controller registration is attempted at the end.

Disconnect clears interface data, marks primary and secondary devices disconnected, flushes pending module-request work, closes extensions, releases resources, and drops references. Suspend and resume simply dispatch to extension suspend/resume hooks through the core.

## Dependencies

This file depends on:

- `em28xx.h` for all board, input, endpoint, mode, audio, GPIO, LED, and device-state definitions.
- USB core APIs for device matching, interface data, descriptors, reference ownership, and driver registration.
- em28xx core helpers from `em28xx-core.c`: register writes, GPIO setup, mode switching, audio setup, extension lifecycle, and resource freeing.
- em28xx I2C helpers such as `em28xx_i2c_register()`, `em28xx_i2c_unregister()`, and `em28xx_do_i2c_scan()`.
- Camera detection from `em28xx-camera.c` via `em28xx_detect_sensor()`.
- Media-controller APIs when `CONFIG_MEDIA_CONTROLLER` is enabled.
- Media/tuner headers and helper libraries for tuner constants, TV EEPROM parsing, decoder/demod platform data, and AC97 constants.
- Linux module-loading support through `request_module()` in modular builds.

## Integration Points

The board table is consumed by the rest of the em28xx driver, including V4L2, DVB, RC, audio, and core transfer code. Board fields selected here determine GPIO sequences, input routing, tuner type, decoder type, XCLK, I2C bus selection, audio mode, LEDs, buttons, IR support, and whether DVB or dual TS support is enabled.

`em28xx_usb_probe()` is the entry point from the USB subsystem and the producer of initialized `struct em28xx` objects. `em28xx-core.c` owns extension dispatch, but this file decides when to call `em28xx_init_extension()` directly and when to request extension modules asynchronously.

The camera integration is early and model-sensitive. For webcam-capable models, `em28xx_card_setup()` calls sensor detection before final board selection; detected sensors can change the board model used later by V4L2 setup.

The media-controller integration is optional. `em28xx_media_device_init()` allocates and initializes a `media_device` from USB product/manufacturer strings, while probe registers it after extensions are requested because topology can change when subdrivers load.

## Risks

- The board table and GPIO sequences encode a large amount of hardware-specific behavior. A small incorrect value can break reset, power, audio mute, tuner, demodulator, or LED behavior for a specific product.
- Generic board detection by EEPROM or I2C hash is explicitly not failproof. Misidentification can select the wrong tuner, GPIO sequence, or transfer mode.
- Probe error paths around initialized resources are delicate. Some failures after partial initialization free `alt_max_pkt_size_isoc` and `dev` directly, while deeper initialization may also have registered media or I2C resources.
- Endpoint classification in `em28xx_check_usb_descriptor()` is heuristic and comments acknowledge that seen endpoint layouts may not cover all devices. Endpoint `0x84` is especially context-dependent between analog bulk and DVB.
- Dual-TS support duplicates much of the device state with `kmemdup()` and then patches selected fields. Shared or stale copied state is a risk if new fields are added to `struct em28xx`.
- Asynchronous module loading means extension initialization can race with later probe-stage topology registration or disconnect; `flush_request_modules()` is required during disconnect.
- USB speed rejection protects common video paths but can be overridden, allowing unsupported runtime behavior on full-speed connections.

## Test and Build Signals

Build signals should cover the USB driver object, exported board table, exported USB ID table, tuner callback, media-controller conditional paths, and all referenced board constants and platform-data structures. Since this file requests several optional modules, modular and built-in configurations both matter.

Runtime probe logs are the primary smoke test: new device identification, detected interface capabilities, board identification, chip ID, selected transfer modes, and warnings for non-validated boards or ambiguous IDs. Device-specific tests should verify that each relevant board still reaches I2C registration, card setup, extension loading, and media-device registration.

Regression scenarios include generic-ID boards, Hauppauge EEPROM parsing, webcam sensor detection, audio-only interfaces, devices with both vendor and USB Audio Class interfaces, full-speed rejection, bulk versus isochronous selection, dual-TS initialization, disconnect during asynchronous module loading, and suspend/resume extension dispatch.
