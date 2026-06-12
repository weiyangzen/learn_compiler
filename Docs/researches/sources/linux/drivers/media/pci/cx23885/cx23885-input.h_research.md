# Research: sources/linux/drivers/media/pci/cx23885/cx23885-input.h

## Purpose

This header exposes the cx23885 rc-core input integration to the core and IR notification code.

## Important APIs/Data Structures

- `cx23885_input_rx_work_handler(struct cx23885_dev *dev, u32 events)` processes deferred IR RX events.
- `cx23885_input_init(struct cx23885_dev *dev)` registers an rc-core input device for supported boards.
- `cx23885_input_fini(struct cx23885_dev *dev)` stops and unregisters the input device.

## Control Flow

- The header has no runtime flow. It lets `cx23885-core.c` call init/fini during PCI probe/remove and lets `cx23885-ir.c` deliver event batches to the input layer.

## Dependencies

- Requires `struct cx23885_dev` and `u32` to be defined by including context.
- Paired with `cx23885-input.c`, which depends on V4L2 subdevice IR operations and rc-core.

## Integration Points

- Included by `cx23885-core.c` for lifecycle wiring.
- Included by `cx23885-ir.c` for RX work dispatch.

## Risks

- The header intentionally exposes only a narrow input API. Any new IR input behavior should remain behind these calls to avoid spreading rc-core details into the core driver.

## Test/Build Signals

- Build signal: callers should compile without implicit declarations, and the implementation should link into the cx23885 module.
