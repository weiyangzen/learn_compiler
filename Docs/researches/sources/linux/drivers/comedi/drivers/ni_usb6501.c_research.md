# Research: sources/linux/drivers/comedi/drivers/ni_usb6501.c

## Purpose
`ni_usb6501.c` is a standalone Comedi USB driver for the National Instruments USB-6501. It implements two simple subdevices: a 24-bit digital I/O block and a single 32-bit counter, both controlled by vendor-specific USB bulk message packets described directly in the source comments.

## Important APIs and Data Structures
- `struct ni6501_private` stores discovered USB endpoints, a mutex that serializes command traffic, and preallocated TX/RX buffers sized from endpoint max packet sizes.
- The protocol is encoded as constant packet templates such as `READ_PORT_REQUEST`, `SET_PORT_DIR_REQUEST`, `READ_COUNTER_REQUEST`, and `GENERIC_RESPONSE`.
- Core helpers are `ni6501_port_command()` and `ni6501_counter_command()`, which fill request buffers, send them via `usb_bulk_msg()`, receive responses, extract payload data, and validate returned packet framing with `memcmp()`.
- Subdevice callbacks are `ni6501_dio_insn_config()`, `ni6501_dio_insn_bits()`, `ni6501_cnt_insn_config()`, `ni6501_cnt_insn_read()`, and `ni6501_cnt_insn_write()`.

## Control Flow
- Probe flow starts through the USB driver table and `ni6501_usb_probe()`, which delegates to `comedi_usb_auto_config()`.
- `ni6501_auto_attach()` allocates private state, discovers the two endpoints, allocates USB buffers, and registers two Comedi subdevices.
- DIO configuration writes the current `s->io_bits` mask into the device with `SET_PORT_DIR`. DIO bit operations then push changed output ports individually and re-read all three ports so Comedi gets the latest state.
- Counter config maps `INSN_CONFIG_ARM`, `DISARM`, and `RESET` to `START_COUNTER`, `STOP_COUNTER`, and a stop-plus-zero-write sequence. Reads and writes transfer a single big-endian 32-bit counter value.
- Detach frees buffers, destroys the mutex, and clears the interface private pointer.

## Dependencies
- Uses `linux/comedi/comedi_usb.h`, Linux USB core helpers, dynamic allocation, and endian conversion helpers like `cpu_to_be32()` and `be32_to_cpu()`.
- Integration with Comedi is entirely through `auto_attach`, `detach`, and subdevice instruction hooks rather than legacy ISA attachment paths.

## Integration Points
- The module binds to USB device ID `0x3923:0x718a`.
- It integrates both a `struct comedi_driver` and a `struct usb_driver`, with `module_comedi_usb_driver()` wiring the pair together.
- Buffer sizing depends on endpoint descriptors found in the current USB alternate setting, and attach fails early if packet sizes are insufficient for the hard-coded protocol frames.

## Risks
- Protocol validation is strict byte-for-byte matching against canned response templates; any firmware revision that changes reserved bytes or framing would be rejected as `-EINVAL`.
- The driver assumes exactly two endpoints and no alternate protocol layouts.
- The DIO path rereads all three ports on every `insn_bits` call, which is simple and correct but can make state reporting dependent on USB latency.

## Test and Build Signals
- `MODULE_DEVICE_TABLE(usb, ni6501_usb_table)` and the paired Comedi/USB driver registration are the main build and binding signals.
- The source comments include a full reverse-engineered packet description, which serves as the primary maintenance aid because there are no in-tree tests or firmware mocks.
