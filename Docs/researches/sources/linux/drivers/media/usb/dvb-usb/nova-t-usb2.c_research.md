# Research: sources/linux/drivers/media/usb/dvb-usb/nova-t-usb2.c

## Purpose
`nova-t-usb2.c` supports the Hauppauge WinTV-NOVA-T USB2 DVB-T receiver using the DiBUSB shared support layer.

## Important APIs/Data Structures
The file defines a Hauppauge RC5 keymap, `nova_t_rc_query()`, `nova_t_read_mac_address()`, the USB ID table, and `nova_t_properties`. It relies on `struct dibusb_device_state` for remote toggle/repeat tracking and `struct dibusb_state` as adapter private data.

## Control Flow
`nova_t_probe()` calls `dvb_usb_device_init()`. The property table selects Cypress FX2 firmware `dvb-usb-nova-t-usb2-02.fw`, DiBUSB power/I2C/streaming/PID helpers, DiB3000MC frontend and tuner attach callbacks, a bulk stream on endpoint `0x06`, and a legacy remote poller. Remote polling issues `DIBUSB_REQ_POLL_REMOTE`, decodes Hauppauge RC5 custom/data/toggle bits, and suppresses early repeats.

## Dependencies
The driver depends on `dibusb.h`, DiBUSB common helpers, DiB3000MC frontend/tuner attach routines, rc input key codes, Cypress firmware loading, and EEPROM access through `dibusb_read_eeprom_byte()`.

## Integration Points
It integrates with the DVB USB core through a single `dvb_usb_device_properties` instance. MAC address reading combines a fixed vendor prefix with three EEPROM bytes. PID filtering uses DiBUSB helpers with 32 filter slots.

## Risks
The comment notes a firmware bug where a newly pressed key may report the previous key. MAC location is described as a working guess. The driver is tightly coupled to DiBUSB helper behavior outside this file.

## Test/Build Signals
Build requires DiBUSB symbols and device IDs. Runtime signals include firmware load, DiB3000MC frontend attach, MAC read, remote key events, PID filter behavior, and transport stream data from endpoint `0x06`.
