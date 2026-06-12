# Research: sources/linux/drivers/gpib/ni_usb/ni_usb_gpib.c

## Purpose
This file implements the Linux-GPIB driver for National Instruments USB-to-GPIB adapters, including NI USB-B, USB-HS, USB-HS+, and compatible Measurement Computing/Keithley IDs. It bridges generic `gpib_interface` operations to a vendor USB protocol built from bulk messages, control requests, interrupt URBs, and register read/write command blocks targeting a TNT4882/NEC7210-like controller behind the USB adapter.

## Important APIs/data structures
- `struct ni_usb_priv` is per-board state: USB interface/endpoints, EOS settings, monitored status bits, bulk/interrupt URBs, transfer mutexes, a bulk timeout timer, product ID, and saved REN state.
- `struct ni_usb_status_block` carries parsed command ID, `ibsta`, device error code, and residual count.
- `struct ni_usb_register` represents an adapter subdevice/register/value tuple for bulk register writes.
- `ni_usb_gpib_interface` exposes read/write/command/control/status/address/poll callbacks to the GPIB core and sets `skip_check_for_command_acceptors`.
- `ni_usb_bus_driver` is the USB probe/disconnect/suspend/resume driver with the NI and compatible USB ID table.
- `ni_usb_send_bulk_msg()` and `ni_usb_receive_bulk_msg()` serialize bulk URBs through `bulk_transfer_lock`, completions, and `bulk_timer`.

## Control flow
USB probe records matching interfaces in `ni_usb_driver_interfaces` under `ni_usb_hotplug_lock`; GPIB attach later claims an unused interface matching `config->device_path`, resets USB configuration, selects endpoints by product ID, performs product-specific readiness or serial-number initialization, starts the interrupt URB, programs interrupt monitoring, initializes GPIB-side registers, and enables status monitoring.

Reads and writes build vendor bulk packets with operation headers, timeout codes, two's-complement counts, optional register commands, four-byte padding, and termination blocks. The driver sends the request under `addressed_transfer_lock`, receives a response, parses status/data blocks, maps NI USB error codes to Linux errors, updates `board->status`, and reports counts/end conditions. Command writes are chunked to 16 bytes because USB-B can report EOS-mode errors for larger command blocks.

Control operations such as take-control, standby, interface-clear, remote-enable, addressing, polls, serial poll response, return-to-local, and T1 delay mostly become small bulk register transactions. The interrupt URB parses status, updates monitored bits, wakes `board->wait`, and resubmits itself. Disconnect, detach, suspend, and resume coordinate with the same hotplug and transfer locks to kill URBs, clear `bus_interface`, reinitialize hardware, and restore IFC/REN state.

## Dependencies
- GPIB core from `gpibP.h`: `gpib_board`, `gpib_board_config`, status bits, events, wait queues, `gpib_register_driver()`, and `gpib_match_device_path()`.
- NEC7210/TNT4882 definitions from `nec7210.h` and `tnt4882_registers.h`.
- Linux USB URBs/control transfers/device tables, plus kernel mutexes, spinlocks, completions, timers, and allocation.

## Integration points
- Module init registers both the USB bus driver and one GPIB interface named `ni_usb_b`; exit unregisters both.
- USB probe/disconnect is decoupled from GPIB attach/detach through `ni_usb_driver_interfaces` and `usb_set_intfdata()`.
- Status changes feed the GPIB core through `board->status`, `push_gpib_event()`, and `wake_up_interruptible(&board->wait)`.
- Product-specific endpoint constants and control requests are defined in `ni_usb_gpib.h`.

## Risks
- Several attach failure paths return after allocating private state, claiming interface data, allocating/submitting URBs, or setting endpoint state without a single cleanup path.
- `ni_usb_init_module()` returns directly if `gpib_register_driver()` fails after successful `usb_register()`, leaving the USB driver registered.
- `ni_usb_detach()` locks transfer mutexes and frees private memory without unlocking them, relying on immediate object destruction.
- Vendor protocol parsing assumes fixed response lengths and layouts; firmware variations can become `-EIO`/`-EINVAL` or diagnostic dumps.
- Some `void` callbacks silently drop transfer/register-write errors, leaving logs as the only signal.

## Test/build signals
- Compile coverage requires Linux USB, GPIB core headers, and TNT4882/NEC7210 register headers.
- Useful runtime signals include USB probe path logs, attach logs showing bus/device/minor/interface, bulk/control length mismatch errors, and raw dumps for malformed protocol blocks.
- Hardware validation should exercise attach/detach, read/write/command transfers, timeout and signal interruption, suspend/resume, disconnect during I/O, status monitoring, and HS/HS+ readiness paths.
