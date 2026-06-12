# Research: sources/linux/drivers/media/rc/imon_raw.c

## Purpose
This USB driver supports early raw iMON IR-only devices. It converts compact USB bit packets into rc-core raw pulse/space events for software protocol decoders.

## Important APIs/Data Structures
`struct imon` holds device pointer, interrupt URB, raw `rc_dev`, 64-bit receive buffer, and input physical path. Key functions are `imon_probe()`, `imon_disconnect()`, `imon_ir_rx()`, and `imon_ir_data()`. `BIT_DURATION` defines each encoded bit as 250 us.

## Control Flow
Probe finds an interrupt-in endpoint, allocates URB and buffer, registers an `RC_DRIVER_IR_RAW` device with all raw decoders enabled and `RC_MAP_IMON_RSC`, then submits the URB. The RX callback parses successful packets and resubmits the URB. `imon_ir_data()` treats the first five bytes as 40 raw signal bits where 1 is space and 0 is pulse, emits duration runs with `ir_raw_event_store_with_filter()`, and marks idle after packet 10.

## Dependencies
It depends on USB core, USB input ID helpers, rc-core raw event APIs, and endian/bit helpers.

## Integration Points
The registered raw rc-device feeds generic software decoders such as `ir-imon-decoder.c`. Device matching is limited to USB ID `04e8:ff30`.

## Risks
Packet interpretation assumes the station sends ten packets with packet number in the low byte. Incorrect idle detection or run-length conversion would break downstream decoders. URB and buffer allocation are manual rather than fully devm-managed, so disconnect/error cleanup must stay paired.

## Test/Build Signals
Runtime signals include raw rc-device registration, interrupt URB resubmission, decoded iMON events through software decoders, and clean disconnect without URB leaks.
