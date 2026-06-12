# Research: sources/linux/drivers/usb/serial/visor.c

## Purpose
`visor.c` implements USB serial support for Handspring Visor, Palm OS, Sony Clie, and related PDA devices. It handles several generations of device-specific enumeration quirks, port-count discovery, endpoint swapping, close notifications, optional interrupt-in monitoring, and generic bulk serial I/O.

## Important APIs/data structures
The file registers three `struct usb_serial_driver` objects: `handspring_device`, `clie_5_device`, and `clie_3_5_device`. They share open/close behavior but differ in ID tables, port count calculation, probe/startup callbacks, and endpoint quirks. `id_table`, `clie_id_5_table`, `clie_id_3_5_table`, and `id_table_combined` provide matching data.

Protocol structures and constants come from `visor.h`, including `visor_connection_info`, `palm_ext_connection_info`, `VISOR_GET_CONNECTION_INFORMATION`, `PALM_GET_EXT_CONNECTION_INFORMATION`, `VISOR_CLOSE_NOTIFICATION`, and function IDs such as HotSync, console, debugger, generic, and remote file system.

## Control flow
`visor_probe()` rejects Samsung ACM devices that reuse an old Palm ID, verifies active configuration 1, and invokes a probe function stored in `id->driver_info` when present. `palm_os_3_probe()` sends `VISOR_GET_CONNECTION_INFORMATION`, validates the returned connection structure, logs port function information, stores the discovered port count in serial-private data for `visor_calc_num_ports()`, and sends a bytes-available request whose response is ignored. `palm_os_4_probe()` sends the extended Palm connection-info request mostly for diagnostics.

`visor_calc_num_ports()` consumes the stored port count and, for Handspring/Kyocera devices with interrupt endpoints, swaps the first two bulk-in and interrupt-in endpoints to match observed Treo/Kyocera wiring. `clie_5_calc_num_ports()` assigns both logical ports to the second bulk-out endpoint for selected Sony devices. `clie_3_5_startup()` sends GET_CONFIGURATION and GET_INTERFACE requests expected by older PEG-300-series devices.

`visor_open()` rejects ports without a read URB, starts generic USB serial I/O, and submits the interrupt-in URB when present. `visor_close()` runs generic close, kills the interrupt URB, and sends `VISOR_CLOSE_NOTIFICATION`. `visor_read_int_callback()` logs interrupt data and continuously resubmits the interrupt URB.

## Dependencies
The file depends on the USB serial core for generic bulk I/O, endpoint setup, and tty lifecycle. It depends on `visor.h` for vendor/product IDs and Palm/Visor request structures. It uses USB control messaging, tty generic open/close, and USB endpoint descriptor manipulation through the `usb_serial_endpoints` object passed by the core.

## Integration points
The driver integrates deeply with `usb-serial.c` probe-time hooks: `probe` performs device-specific interrogation, `calc_num_ports` adjusts port count and endpoint mapping, and `attach` for Clie 3.5 performs legacy setup. Runtime data transfer is generic except for optional interrupt endpoint monitoring and close notification. Userspace sees one or two `ttyUSB*` ports depending on discovered or fixed device layout.

## Risks
Many behaviors encode historical hardware quirks, including endpoint swaps and forced endpoint sharing. Incorrect matching can bind devices that have the same vendor/product ID but expose a different class, which is why the Samsung ACM rejection exists. `palm_os_3_probe()` trusts at most two connection records and falls back to two ports when the device reports invalid data. Interrupt data is not interpreted, only logged and resubmitted. Close notification failures are not propagated to userspace.

## Test/build signals
Build checks should include all three serial-driver objects and the combined ID table. Runtime validation should cover Palm OS 3 connection-info parsing, Palm OS 4 extended-info request, Treo/Kyocera endpoint swapping, Clie 5 bulk-out endpoint remapping, Clie 3.5 legacy control requests, rejection of Samsung ACM devices, generic open/read/write, interrupt URB resubmission, close notification, and correct tty port counts.
