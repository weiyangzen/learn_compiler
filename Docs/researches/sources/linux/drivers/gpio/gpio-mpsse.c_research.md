# Research: sources/linux/drivers/gpio/gpio-mpsse.c

## Purpose
This USB driver exposes FTDI MPSSE GPIO pins as a 16-line sleeping gpiochip. It supports bulk-commanded GPIO get/set, direction control, optional device quirks for valid pins and names, and polled edge interrupt simulation.

## Important APIs/Data Structures
`struct mpsse_priv` stores the gpiochip, USB device/interface/endpoints, worker list, IRQ synchronization primitives, atomic IRQ type/enabled state, output and direction shadow bytes, valid input/output masks, and a bulk input buffer. `struct mpsse_worker` represents polling work. `struct mpsse_quirk` supplies per-device line names and valid direction masks.

## Control Flow
`gpio_mpsse_probe()` allocates state, assigns an IDA ID, initializes locks, builds a unique chip label, applies quirks or defaults all pins to input/output capable, discovers bulk endpoints, resets the device bitmode, enters MPSSE mode, configures a child irqchip, and registers the gpiochip. GPIO set/get issue MPSSE set/get bank commands over USB bulk transfers while holding `io_mutex`. Direction operations update MPSSE direction shadow bits and write the bank. IRQ enable starts a polling worker when the first IRQ is enabled; the worker reads enabled input pins every millisecond, detects configured edges, and dispatches child IRQs. Disconnect cancels workers and clears interface data.

## Dependencies
The driver depends on USB core, FTDI MPSSE command semantics, gpiolib, IRQ domains through gpiolib, workqueues, IDA allocation, and kernel bitmap helpers. It matches SeaLevel `0x0c52:0xa064` and FTDI/Bryx `0x0403:0x6988`.

## Integration Points
Quirked devices can expose named and direction-limited lines through `init_valid_mask`; otherwise all 16 lines are considered both input and output capable. The gpiochip `offset` is based on USB interface number, which helps multi-interface devices. The child irqchip has no hardware parent and relies entirely on polling.

## Risks
IRQ polling uses USB I/O from workqueue context and may miss fast edges between polls. `gpio_mpsse_disconnect()` does not take `io_mutex` before clearing `priv->intf`, so outstanding GPIO I/O must be considered during disconnect. Edge dispatch uses manual local IRQ state manipulation around `generic_handle_irq()`. Direction support is constrained by quirk masks, and unsupported line use returns `-EOPNOTSUPP`.

## Test/Build Signals
Build with USB, gpiolib, workqueue, and IRQ support. Runtime tests should confirm MPSSE mode transitions, endpoint discovery, get/set for both banks, quirked valid-mask behavior, disconnect cleanup, and polled rising/falling/both-edge events on input-capable pins.
