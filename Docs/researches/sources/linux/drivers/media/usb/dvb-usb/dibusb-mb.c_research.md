# Research: sources/linux/drivers/media/usb/dvb-usb/dibusb-mb.c

## Purpose
This file is the USB driver for DiBUSB devices based on the DiB3000M-B demodulator family. It defines the USB ID table, property variants for several firmware/controller combinations, frontend and tuner attach callbacks, and the module's USB probe/disconnect binding.

## Important APIs/Data Structures
- `dibusb_dib3000mb_frontend_attach` attaches a DiB3000MB frontend and stores demod operations in `struct dibusb_state`.
- `dib3000mb_i2c_gate_ctrl` forwards tuner I2C gate control through `st->ops.tuner_pass_ctrl`.
- `dibusb_thomson_tuner_attach`, `dibusb_panasonic_tuner_attach`, and `dibusb_tuner_probe_and_attach` select and attach supported PLL tuners.
- `dibusb_dib3000mb_table[]` is order-coupled to the local USB ID enum.
- Property blocks include `dibusb1_1_properties`, `dibusb1_1_an2235_properties`, `dibusb2_0b_properties`, and `artec_t1_usb2_properties`.

## Control Flow
`dibusb_probe` tries each property block with `dvb_usb_device_init` until one matches. The common framework then loads the configured Cypress firmware if needed, registers the DiBUSB I2C algorithm, allocates adapter private state, initializes streams, attaches the DiB3000MB frontend, probes or attaches the tuner, sets up legacy remote polling, and registers DVB interfaces. Tuner probing opens the demod I2C gate, checks the Panasonic address, and picks Panasonic or Thomson behavior from the response.

## Dependencies
The file includes `dibusb.h` and depends on `dibusb-common.c` for shared I2C, power, streaming, PID filtering, remote map, and RC query helpers. It also depends on DiB3000MB and DVB PLL attach functions, Cypress firmware loading through the common dvb-usb firmware path, and USB ID macros.

## Integration Points
This driver integrates with the common dvb-usb lifecycle through `struct dvb_usb_device_properties`. It registers as USB driver `dvb_usb_dibusb_mb` and uses `dvb_usb_device_exit` for disconnect. It also exposes device variants that differ mainly by firmware name, Cypress controller type, stream endpoint, power control callback, and tuner strategy.

## Risks
The USB ID table order is explicitly marked as stable; reordering breaks property references. The tuner-probe I2C sequence assumes specific response behavior and can misclassify hardware if the gate or read fails. USB 1.1 variants rely on hardware PID filtering to fit bandwidth limits. Firmware names and endpoints differ by product variant, so sharing a property block incorrectly can break initialization or streaming.

## Test/Build Signals
Build should resolve DiB3000MB and DVB PLL attach dependencies plus exported DiBUSB common symbols. Runtime validation includes firmware download for AN2135/AN2235/FX2 devices, correct warm-state matching, frontend registration, tuner type detection, stream data on endpoint `0x02` or `0x06`, PID-filtered playback on full-speed USB, and legacy remote key events.
