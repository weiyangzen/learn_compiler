# Research: sources/linux/drivers/media/rc/ir_toy.c

## Purpose
This USB driver supports Dangerous Prototypes USB IR Toy and IR Droid devices in sampling mode. It registers a raw receiver/transmitter with rc-core and translates USB packets to/from raw IR events.

## Important APIs/Data Structures
`struct irtoy` tracks USB device, rc-device, bulk URBs, I/O buffers, command completion, state machine, pulse polarity, transmit buffer progress, version fields, and physical path. Important functions are `irtoy_probe()`, `irtoy_disconnect()`, `irtoy_setup()`, `irtoy_command()`, `irtoy_response()`, `irtoy_tx()`, and `irtoy_tx_carrier()`.

## Control Flow
Probe finds 64-byte bulk in/out endpoints, allocates buffers and URBs, starts the input URB, resets the device, queries firmware/protocol versions, enters sample mode, checks minimum firmware, registers rc-core, and stores interface data. Input callbacks dispatch responses by state: command replies complete setup, normal IR data becomes raw events in 21 us units, and TX replies drive chunked transmit progress. Transmit exits/re-enters sample mode, sends TXSTART, streams big-endian durations as requested by device free-space replies, and verifies emitted byte count.

## Dependencies
It depends on USB core, rc-core raw RX/TX APIs, completions, unaligned endian helpers, and module USB driver registration.

## Integration Points
rc-core uses `tx_ir` and `s_tx_carrier` for transmit and raw decoders for receive. USB IDs match IR Toy and IR Droid CDC data interfaces.

## Risks
The driver has a stateful USB command protocol; unexpected replies or timeouts can leave hardware in an uncertain state and trigger reset/setup recovery. TX uses a temporary buffer referenced by callback-driven chunk submission until command completion, so completion ordering is critical. Firmware below v20 is rejected.

## Test/Build Signals
Signals include endpoint discovery, setup/version logs, firmware rejection path, raw receive decoding, transmit success with emitted-byte verification, carrier command validation, timeout recovery, and clean disconnect freeing both URBs and buffers.
