# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-cards.c

## Purpose
`cx231xx-cards.c` is the board and USB binding layer for the cx231xx driver. It declares supported board configurations and USB IDs, manages probe/disconnect, initializes the core device object, registers V4L2/media/I2C/analog/MPEG/extension resources, configures tuners and decoder subdevices, and releases resources on errors or disconnect.

## Important APIs/Data Structures
- Module parameters: `tuner`, `transfer_mode`, and `disable_ir` select tuner override, ISO versus bulk transfer mode, and IR behavior.
- Allocation tracking: `cx231xx_devused` reserves device numbers up to `CX231XX_MAXBOARDS`.
- Board tables: `RDE250_XCV_TUNER` is a GPIO reset sequence; `cx231xx_boards[]` maps board IDs to names, tuner/demod addresses, I2C masters, GPIOs, output modes, DVB capability, MPEG 417 capability, norms, external AV flags, and input routing.
- USB IDs: `cx231xx_id_table[]` maps vendor/product IDs to `CX231XX_BOARD_*` models and is exported with `MODULE_DEVICE_TABLE`.
- Tuner callbacks: `cx231xx_tuner_callback()` resets XC5000 tuners or routes TDA18271 AGC control through board GPIO.
- Probe helpers: `cx231xx_pre_card_setup()`, `cx231xx_card_setup()`, `cx231xx_config()`, `cx231xx_config_i2c()`, `cx231xx_media_device_init()`, `cx231xx_init_dev()`, and `cx231xx_init_v4l2()`.
- USB driver object: `cx231xx_usb_driver` installs `.probe = cx231xx_usb_probe`, `.disconnect = cx231xx_usb_disconnect`, and the ID table.

## Control Flow
`cx231xx_usb_probe()` only binds interface number 1, reserves a device number, allocates `struct cx231xx`, sets defaults such as `USE_ISO = transfer_mode`, records USB speed and IAD count, stores interface data, optionally initializes a media device, registers the V4L2 device, and then calls `cx231xx_init_dev()`.

`cx231xx_init_dev()` initializes locks, waitqueues, function pointers for USB control/GPIO I2C operations, reads PCB configuration with `initialize_cx231xx()`, applies special alternate settings for Video Grabber and USBLive2 boards, runs pre-card setup, initializes I2C buses, registers cx25840/tuner subdevices in `cx231xx_card_setup()`, sizes default video dimensions from the norm, initializes video/VBI queues, adds the device to the global list, registers the MPEG 417 device if `has_417`, registers analog devices, initializes IR, and initializes registered extensions.

After `cx231xx_init_dev()`, probe discovers endpoint addresses and max packet sizes for video, VBI, sliced CC, and optional TS1 interfaces using PCB interface indices. It then performs board-specific GPIO actions for Video Grabber and RDE253S, requests auxiliary modules, and, when media controller is enabled, creates media entities and registers the media device.

`cx231xx_card_setup()` copies the selected board definition into `dev->board`, sets tuner type/address, creates the cx25840 decoder subdevice for AV decoder boards, loads cx25840 firmware, creates the tuner subdevice when present, configures it, and reads/parses Hauppauge EEPROM data for selected boards.

Disconnect marks the device disconnected, flushes asynchronous module requests, wakes waitqueues, tears down active URBs if users still hold the device, closes extensions, and releases all resources immediately when no users remain.

## Dependencies
- Includes `cx231xx.h`, tuner and tv EEPROM media headers, cx25840 interface headers, DVB USB IDs, and tuner-specific headers `xc5000.h` and `tda18271.h`.
- Uses APIs from the cx231xx core, analog video, MPEG 417, IR, I2C, extension, media controller, and DVB/ALSA module-loading paths.
- Board definitions refer to constants and structures declared outside this file, including `CX231XX_BOARD_*`, `CX231XX_VMUX_*`, `CX231XX_VIN_*`, `CX231XX_AMUX_*`, `I2C_*`, GPIO bit names, and V4L2 standards.
- Probe depends on `dev->current_pcb_config` populated by `initialize_cx231xx()` before endpoint discovery.

## Integration Points
- Board metadata drives `cx231xx-avcore.c` power sequencing, input muxing, DIF setup, AGC mux GPIO, tuner GPIO reset, and GPIO I2C pins.
- `dev->board.has_417` gates `cx231xx_417_register()` from `cx231xx-417.c`.
- `dev->has_alsa_audio` gates asynchronous request of `cx231xx-alsa`, whose extension is implemented in `cx231xx-audio.c`.
- `dev->board.has_dvb` gates asynchronous request of `cx231xx-dvb`.
- Media-controller integration connects V4L2 entities and media graph creation after core V4L2/analog setup.

## Risks
- Probe ordering calls `cx231xx_init_dev()` before endpoint sizing in `cx231xx_init_v4l2()`; paths that assume endpoint max packet sizes during earlier initialization must be audited carefully.
- The global `cx231xx_devused` bit is cleared in several error paths; missed paths can leak device numbers.
- Board table accuracy is critical. Wrong I2C master, demod address, GPIO, norm, or external AV flag can produce silent hardware failures.
- Asynchronous module request and disconnect require `flush_request_modules()` to avoid module loading after device teardown.
- Several board-specific behaviors are hard-coded by model ID, including Video Grabber alternate settings, oscillator/reset, Astrometa demod GPIO, and RDE253S sleep GPIO.
- The `tuner` and `disable_ir` module parameters are declared here, but this file does not visibly apply all of them in the shown logic.

## Test/Build Signals
- Build coverage requires USB, V4L2, media controller conditionals, I2C, tuner, cx25840, and board ID definitions from the driver header.
- Probe success signals include matching interface 1, successful IAD validation, V4L2 registration, PCB config read, I2C bus init, subdevice registration, endpoint packet-size discovery, and media device registration when enabled.
- Runtime tests should plug representative boards from the USB ID table, test both ISO and bulk transfer modes, verify analog capture, tuner configuration, DVB module request for hybrid boards, ALSA module request, MPEG node registration for boards with `has_417`, and clean disconnect while open and while idle.
- EEPROM parsing should be checked on Hauppauge models that read from I2C address `0xa0 >> 1`.
