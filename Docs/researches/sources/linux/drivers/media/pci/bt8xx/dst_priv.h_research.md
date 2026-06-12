# Research: sources/linux/drivers/media/pci/bt8xx/dst_priv.h

## Purpose
Private bridge header between the DST frontend driver and the bt878 transport/GPIO control layer.

## Important APIs/Data Structures
Defines `struct dst_gpio_enable`, `struct dst_gpio_output`, `struct dst_gpio_read`, and `union dst_gpio_packet`, which multiplex enable, write, read, and packet-size requests. Command IDs are `DST_IG_ENABLE`, `DST_IG_WRITE`, `DST_IG_READ`, and `DST_IG_TS`. Declares `bt878_device_control()`.

## Control Flow
No executable flow. `dst.c` fills a `union dst_gpio_packet` and calls `bt878_device_control()` with one of the command IDs to manipulate RDC/PIO/reset lines or TS packet size.

## Dependencies
Requires integer types such as `u32` and `unsigned long` from includers, and forward-declares `struct bt878`. The actual control implementation lives outside the listed files.

## Integration Points
Used by `dst.c` low-level helpers `dst_packsize()`, `dst_gpio_outb()`, and `dst_gpio_inb()` to access bt878-side GPIO and TS controls without directly depending on bt878 internals.

## Risks
The union command ABI must match `bt878_device_control()` exactly; field mismatch would produce wrong GPIO direction, levels, or TS packet size. There is no type safety between command ID and active union member. The header lacks its own include guard in the inspected source, so repeated inclusion depends on surrounding include discipline.

## Test/Build Signals
Build requires a visible prototype-compatible `bt878_device_control()` implementation and included fixed-width integer types. Runtime signals are successful DST reset/PIO toggling, readable GPIO ready bits, and correct TS188/TS204 packet size switching.
