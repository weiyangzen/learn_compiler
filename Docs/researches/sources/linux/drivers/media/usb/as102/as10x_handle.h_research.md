# Research: sources/linux/drivers/media/usb/as102/as10x_handle.h

## Purpose
This header defines the AS10x bus-operation callback table used to decouple protocol command builders from the concrete USB transport.

## Important APIs/data structures
`struct as102_priv_ops_t` contains callbacks for firmware packet upload, command send/transfer, stream start/stop, target reset, read/write, and endpoint-2 reads. It also defines register access width constants `REGMODE8`, `REGMODE16`, and `REGMODE32`.

## Control flow
The header itself has no executable control flow. `as102_usb_drv.c` fills an instance of this operations table with USB implementations, and command/firmware code calls through `bus_adap->ops` to perform transport-specific work.

## Dependencies
It forward-declares `struct as10x_bus_adapter_t` and `struct as102_dev_t`, then includes `as10x_cmd.h` for command type visibility.

## Integration points
This is the main abstraction boundary between AS10x protocol code and USB-specific I/O. `as102_drv.c`, `as102_fw.c`, and `as10x_cmd*.c` all rely on the callbacks supplied during USB probe.

## Risks
Several callbacks are optional or unused in the listed files, so callers must check for NULL when appropriate. Signature changes require synchronized updates across the USB transport and all command users. Because the operations table exposes low-level reset/read-write capabilities, misuse can bypass higher-level locking.

## Test/build signals
Compile-time validation should ensure every callback type matches the implementation in `as102_usb_drv.c`. Runtime validation is successful command transfer, firmware packet upload, and stream URB start/stop through the installed operations table.
