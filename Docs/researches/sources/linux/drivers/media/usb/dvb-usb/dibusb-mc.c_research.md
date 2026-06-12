# Research: sources/linux/drivers/media/usb/dvb-usb/dibusb-mc.c

## Purpose
This file is the USB driver for DiBUSB USB2.0 devices based on DiB3000M-C/P demodulators. It defines supported USB IDs, a single shared device-property block, and the USB driver registration for the MC/P family.

## Important APIs/Data Structures
- `dibusb_mc_probe` calls `dvb_usb_device_init` with `dibusb_mc_properties`.
- `dibusb_dib3000mc_table[]` maps cold and warm IDs for DiBcom, Artec, Lite-On, MSI, Grandtec, Leadtek, Humax/Coex, and related devices.
- `dibusb_mc_properties` configures Cypress FX2 firmware `dvb-usb-dibusb-6.0.0.8.fw`, one adapter, one frontend, 32-entry PID filtering, endpoint `0x06` bulk streaming, DiBUSB I2C, shared DiBUSB power/stream helpers, and legacy RC support.
- `dibusb_mc_driver` registers as `dvb_usb_dibusb_mc`.

## Control Flow
When USB probe matches the ID table, `dvb_usb_device_init` handles cold/warm state detection, firmware loading, I2C registration, stream initialization, DVB registration, frontend attach through `dibusb_dib3000mc_frontend_attach`, tuner attach through `dibusb_dib3000mc_tuner_attach`, and remote setup. Disconnect uses `dvb_usb_device_exit`.

## Dependencies
This file includes `dibusb.h` and depends on exported helpers from `dibusb-common.c` and `dibusb-mc-common.c`. It also depends on Cypress FX2 firmware loading in the common dvb-usb firmware path and on the USB ID macro set used by `DVB_USB_DEV()`.

## Integration Points
The driver is a thin property-table integration point between the Linux USB subsystem and the common dvb-usb/DiBUSB library code. It delegates all hardware protocol details to the shared DiBUSB helpers and all demod/tuner details to `dibusb-mc-common.c`.

## Risks
The USB ID enum order must stay aligned with `dibusb_dib3000mc_table[]` and the property descriptions. All devices share one property block, so endpoint, firmware, PID count, and RC assumptions must remain valid across the whole supported set. Legacy RC map size is a fixed literal and must match the common map.

## Test/Build Signals
Build should link against the DiBUSB common and MC common objects. Runtime smoke tests include firmware load to warm state, matching each advertised cold/warm pair, creation of the I2C adapter and DVB frontend, successful stream reception on endpoint `0x06`, 32-entry hardware PID filtering, and remote polling through the common DiBUSB map.
