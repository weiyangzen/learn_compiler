# Research: sources/linux/drivers/media/pci/cx23885/cx23885-input.c

## Purpose

This file exposes supported cx23885 infrared receivers as Linux rc-core input devices. It configures IR receive parameters per board, consumes raw IR pulse events from the V4L2 IR subdevice, handles FIFO overruns, and registers/unregisters the `rc_dev`.

## Important APIs/Data Structures

- `cx23885_input_init()` allocates `struct cx23885_kernel_ir`, creates an `RC_DRIVER_IR_RAW` device, chooses the keymap/protocol set, and registers it.
- `cx23885_input_fini()` stops IR hardware and frees the rc-core device and strings.
- `cx23885_input_rx_work_handler()` receives V4L2 IR event flags from `cx23885-ir.c` work handling.
- `cx23885_input_process_measurements()` drains `ir_raw_event` arrays from `sd_ir->ir.rx_read` and forwards them to rc-core.
- `cx23885_input_ir_start()`, `cx23885_input_ir_stop()`, `cx23885_input_ir_open()`, and `cx23885_input_ir_close()` bridge rc-core open/close to subdevice receive parameters.
- `atomic_t ir_input_stopping` in `struct cx23885_dev` mitigates races between close/stop and overrun restart handling.

## Control Flow

- Core calls `cx23885_input_init()` after IRQ setup and IR PCI interrupt enable. Unsupported boards or missing `sd_ir` return `-ENODEV`.
- Initialization chooses board-specific keymaps such as Hauppauge, Terratec, TeVii, Total Media, TBS, DVBSky, or TT, allocates names/physical path strings, fills rc-core identity fields from PCI IDs, and registers the device.
- When userspace opens the rc device, `cx23885_input_ir_start()` reads current IR parameters, sets pulse-width mode and board-specific carrier/filter/invert settings, enables receive interrupts, and clears shutdown.
- IR subdevice notifications flow through `cx23885-ir.c` into `cx23885_input_rx_work_handler()`, which stops/restarts hardware around overruns and drains available pulse events into rc-core.
- On close or fini, `cx23885_input_ir_stop()` repeatedly sets shutdown/disable until observed, then flushes AV, RX, and TX work before device resources are released.

## Dependencies

- rc-core raw IR APIs, `struct rc_dev`, keymap constants, and `ir_raw_event_*()` helpers.
- V4L2 subdevice IR operations: `rx_g_parameters`, `rx_s_parameters`, and `rx_read`.
- Board IDs and `struct cx23885_kernel_ir` from `cx23885.h`.
- Work items and notifications are prepared by `cx23885-core.c` and dispatched by `cx23885-ir.c`.

## Integration Points

- `cx23885_ir_rx_work_handler()` calls `cx23885_input_rx_work_handler()` only when `dev->kernel_ir` exists.
- Core starts input initialization after IR interrupt setup because some controllers can interrupt as soon as enabled.
- The V4L2 IR subdevice may be the cx25840 AV core or the integrated CX23888 IR block; this file only uses the subdevice operations and does not know the register backend.

## Risks

- Board lists are duplicated between init, start, and event handling; adding IR support to a board requires updating all relevant switches consistently.
- Overrun handling intentionally disables and re-enables RX; races with close are mitigated but still depend on correct `shutdown` propagation by the subdevice.
- Raw event draining loops until the subdevice returns zero bytes; a broken subdevice could spin or starve workqueue processing.
- Keymap guesses for some boards may be functionally wrong even when IR capture works.

## Test/Build Signals

- Build signal: `cx23885_input_*` symbols must match declarations in `cx23885-input.h` and rc-core APIs.
- Probe signal: supported boards should create an rc-core input device named `cx23885 IR (<board>)`.
- Runtime signal: `ir-keytable` should see the selected map and decoded key events after opening the device.
- Error signal: hardware overruns should result in rc-core overflow notifications but should not leave RX permanently disabled.
