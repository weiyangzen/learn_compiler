# Research: sources/linux/drivers/media/usb/dvb-usb/cxusb.c

## Purpose

`cxusb.c` is the main DVB USB driver for Conexant USB reference-design devices and several related DViCO, AVerMedia, Conexant, and Mygica products. It registers the USB driver, identifies supported USB IDs, defines per-device `dvb_usb_device_properties`, implements the bridge control protocol, exposes an I2C adapter over USB commands, attaches demodulators and tuners, controls streaming and power, handles remote-control polling, and coordinates Medion MD95700 analog/digital mode sharing.

The file is both common bridge glue and a device table. Much of the behavior is selected by the `dvb_usb_device_properties` instance matched during probe.

## Important APIs And Data Structures

`cxusb_ctrl_msg()` is the central USB control helper. It prefixes a command byte to an optional write payload in the shared `cxusb_state.data` buffer, calls `dvb_usb_generic_rw()`, copies an optional read response, and serializes access with `d->data_mutex`.

`cxusb_i2c_algo` exposes `cxusb_i2c_xfer()` to the DVB USB core. The transfer function translates I2C reads, writes, and write-then-read transactions into bridge commands `CMD_I2C_READ` and `CMD_I2C_WRITE`, with Medion-specific tuner GPIO switching around certain I2C addresses.

`struct cxusb_state` and `struct cxusb_medion_dev` are defined in `cxusb.h`; this file initializes the Medion private state and otherwise uses `cxusb_state` for GPIO refresh state, I2C client tracking, shared command buffer, stream mutex fields, and frontend hook storage.

Device matching is driven by `enum cxusb_table_index`, `cxusb_table[]`, and many `struct dvb_usb_device_properties` definitions. Each properties block specifies firmware handling, private data size, power control, I2C algorithm, remote-control behavior, frontend and tuner attach callbacks, stream endpoint configuration, and device descriptions.

Frontend/tuner attach callbacks cover CX22702, LGDT3303, MT352, ZL10353, DiB7000P, LGS8GXX, ATBM8830, simple tuner, DVB PLL, XC2028/XC3028, MXL5005S, MAX2165, and DiB0070 paths.

Medion ownership is managed by `cxusb_medion_get()` and `cxusb_medion_put()`, using `enum cxusb_open_type` and an open counter to serialize analog and digital use.

## Control Flow

USB probe first attempts to initialize the Medion properties. For Medion, it validates that the interface has an alternate setting with an isochronous IN endpoint 2, powers the device, switches to analog, registers analog V4L2 support, switches back to digital, powers down, releases INIT mode, and returns. For all other supported devices, probe tries the properties blocks in sequence until `dvb_usb_device_init()` succeeds.

Disconnect unregisters Medion analog devices when applicable, unregisters tuner and demodulator I2C clients stored in private state, then exits the DVB USB device.

Power control is device-specific. The default sends `CMD_POWER_ON` or `CMD_POWER_OFF`; Medion blocks DVB core power-off while analog mode is active. Bluebird power-off is a no-op, Nano2 also turns off an LED, AVerMedia uses an additional resume register sequence, and D680/Mygica assert digital mode after power-up.

Streaming control is also device-specific. The common path optionally acquires Medion digital ownership, sends `CMD_STREAMING_ON` or `CMD_STREAMING_OFF`, and releases digital ownership on stop. AVerMedia uses `CMD_AVER_STREAM_ON/OFF`. D680/Mygica drain bulk pipes before starting and use the common Conexant streaming command.

Frontend attach callbacks set USB alternate interfaces, switch bridge modes with `CMD_DIGITAL`, pulse/reset GPIOs where needed, attach demodulators, and sometimes probe for optional IR hardware. Tuner attach callbacks attach the tuner behind the frontend and may install callbacks or override frontend tuner operations.

Medion mode switching is centralized in `cxusb_medion_set_mode()`: it locks the I2C mutex, selects USB interface alternate setting 6 for digital or 1 for analog, clears bulk pipe halts, sends `CMD_DIGITAL` or `CMD_ANALOG`, and marks GPIO write state for refresh because switching mode appears to reset GPIOs.

Firmware handling for Bluebird devices includes cold/warm detection via USB descriptor class fields and patching DViCO warm product IDs into downloaded firmware images before calling `usb_cypress_load_firmware()`.

## Dependencies

This file depends on the DVB USB core, Cypress FX2 firmware loading helpers, USB core APIs, I2C core, RC core, and many demodulator/tuner headers included at the top of the file. It also depends on `cxusb.h` for command constants, private structures, debug macros, and Medion analog declarations.

Several properties reference external firmware files such as `dvb-usb-bluebird-01.fw` and `dvb-usb-bluebird-02.fw`. Device-specific attach functions depend on the corresponding frontend and tuner modules being available for `dvb_attach()`.

## Integration Points

The Linux USB subsystem enters through `cxusb_driver` and `module_usb_driver()`. DVB USB core integration occurs through `dvb_usb_device_init()`, `dvb_usb_device_exit()`, `dvb_usb_device_properties`, adapter/frontend callbacks, `DVB_DEFINE_MOD_OPT_ADAPTER_NR()`, and the provided I2C algorithm.

Medion analog integration crosses into `cxusb-analog.c` through `cxusb_medion_register_analog()`, `cxusb_medion_unregister_analog()`, and `cxusb_medion_analog_init()`. The reverse direction uses `cxusb_ctrl_msg()`, `cxusb_medion_get()`, and `cxusb_medion_put()`.

Remote-control integration uses either bridge command polling, I2C reads from an IR decoder, or D680-specific command reads, then reports scancodes with `rc_keydown()` using device-specific key maps and allowed protocol bits.

I2C client cleanup relies on private state fields `i2c_client_tuner` and `i2c_client_demod`, which may be populated by attach code in this file or by related driver helpers.

## Risks

The I2C bridge protocol has strict `MAX_XFER_SIZE` limits and multiple subtly different transaction encodings. Changes to message packing can break demodulator and tuner communication across many device variants.

Medion mode ownership is delicate. Analog and digital paths share hardware, USB interfaces, I2C bus access, power state, and GPIO state. `cxusb_medion_get()` can fail with `-EBUSY` or `-EAGAIN`, and callers must release matching acquisitions.

Device-property ordering in probe matters because several devices share firmware families or USB IDs. A wrong properties match can select the wrong frontend attach path, firmware behavior, endpoint, or remote-control method.

Many hardware sequences are based on observed behavior rather than complete specifications. Comments mark guessed commands, FIXME tuner configs, required drain loops, and unexplained AVerMedia resume register writes.

The firmware patch path copies and mutates firmware images based on hard-coded offsets. Size checks reduce overrun risk, but new firmware layouts could fail to patch or patch the wrong bytes.

## Test And Build Signals

Build signals include successful resolution of all frontend and tuner attach symbols under the selected media configuration, successful compilation of the large `dvb_usb_device_properties` initializers against current DVB USB structures, and no missing Medion analog symbols when analog support is enabled or disabled.

Runtime probe signals include matching the expected USB ID table entry, successful firmware download for cold Bluebird devices, correct frontend and tuner attachment, successful I2C reads/writes through the bridge, remote-control events using the configured keymap, and transport stream data arriving from the configured bulk endpoint.

Medion-specific runtime signals include successful analog registration during probe, clean analog/digital mode switching, DVB streaming refusing to start while analog owns the device, and power-off being blocked while analog mode is active.
