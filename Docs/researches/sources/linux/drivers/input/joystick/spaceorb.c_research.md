# Research: sources/linux/drivers/input/joystick/spaceorb.c

## Purpose
This file implements the SpaceTec SpaceOrb 360 and Avenger 6DOF controller driver. It receives RS-232 serio packets, validates checksums, decodes six axes and six buttons, and registers a Linux input device.

## Important APIs and Data Structures
- `struct spaceorb` stores the input device, current packet index, packet buffer, and physical path.
- `spaceorb_buttons` maps six button bits to `BTN_TL`, `BTN_TR`, `BTN_Y`, `BTN_X`, `BTN_B`, and `BTN_A`.
- `spaceorb_axes` maps six decoded axis values to `ABS_X`, `ABS_Y`, `ABS_Z`, `ABS_RX`, `ABS_RY`, and `ABS_RZ`.
- `spaceorb_xor` is used to de-obfuscate data packet bytes.
- `spaceorb_process_packet()` handles reset (`R`), data (`D`), button-only (`K`), and error (`E`) packets.
- `spaceorb_interrupt()` frames packets by detecting bytes without bit 7 set as starts and stripping bit 7 from stored data.

## Control Flow
On serio connection, the driver allocates state, sets up button and absolute-axis capabilities, opens the serio port, and registers the input device. Incoming serial bytes reset packet collection when the high bit is clear; previous buffered data is processed before starting a new packet. Data packets must XOR to zero across all bytes, then packet-specific parsing reports input events and synchronizes.

## Dependencies
The file depends on serio, input, module, kernel logging, and allocation APIs. It binds to `SERIO_SPACEORB` over `SERIO_RS232` and identifies devices as `BUS_RS232`.

## Integration Points
The driver registers with `module_serio_driver(spaceorb_drv)`. Its input device is named `SpaceTec SpaceOrb 360 / Avenger` and provides six absolute axes in `-508..508` plus six buttons. It emits informational reset messages containing device text from the reset packet.

## Risks
The packet checksum is a simple XOR and malformed packets are silently discarded. Data decoding uses dense bitfield extraction and XOR transformation, which is prone to off-by-one errors. Packet length checks are strict, so partial serial loss causes dropped reports until framing is regained. Error messages iterate fixed error bits and do not otherwise recover device state.

## Test and Build Signals
Build signals are successful compilation with serio/input support and module registration. Runtime validation should feed reset, data, button, and error packets through serio and verify axis ranges, button transitions, checksum rejection, and resynchronization after malformed bytes.
