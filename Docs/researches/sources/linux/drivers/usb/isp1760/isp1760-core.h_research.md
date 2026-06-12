# Research: sources/linux/drivers/usb/isp1760/isp1760-core.h

## Purpose
Declares the shared ISP1760 device container, board/chip flags, common registration APIs, pullup control, and small regmap helper wrappers used by the host and gadget sides.

## Important APIs/Data Structures
`ISP1760_FLAG_*` constants encode bus width, peripheral enable, overcurrent mode, DMA handshake polarity, chip variant, and interrupt polarity/triggering. `struct isp1760_device` stores the parent device, flags, optional reset GPIO, `struct isp1760_hcd`, and `struct isp1760_udc`. Public functions are `isp1760_register()`, `isp1760_unregister()`, and `isp1760_set_pullup()`. Inline helpers wrap `regmap_field_read/write()` and `regmap_read/write()`.

## Control Flow
The header has no standalone runtime flow. Bus glue calls `isp1760_register()` with a memory resource, IRQ, flags, and device; role code then uses the shared helper accessors to read and write chip fields.

## Dependencies
Depends on `linux/ioport.h`, `linux/regmap.h`, and the local `isp1760-hcd.h` and `isp1760-udc.h` headers. It forward-declares device and GPIO types to keep the public surface compact.

## Integration Points
This is the common contract between `isp1760-if.c`, `isp1760-core.c`, `isp1760-hcd.c`, and `isp1760-udc.c`. The flag definitions are populated from OF or PCI data and consumed by core setup.

## Risks
Flags are bitmasks passed across files; adding new flags requires preserving unique bits and updating platform parsing. The helper wrappers ignore regmap return codes, so callers assume register access succeeds. The shared container embeds both HCD and UDC even when only one role is active.

## Test/Build Signals
Build failures around incomplete HCD/UDC types or duplicate flag values would surface here. Runtime signals are correct interpretation of bus-width and chip-variant flags during `isp1760_register()`.
