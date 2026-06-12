# Research: sources/linux/drivers/i2c/busses/i2c-tiny-usb.c

## Purpose
`i2c-tiny-usb.c` exposes the i2c-tiny-usb USB firmware as a Linux `i2c_adapter`. It converts kernel I2C messages into vendor-specific USB control transfers and registers adapters for the FTDI-donated and EZPrototypes USB IDs.

## Important APIs/Data Structures
The central state is `struct i2c_tiny_usb`, containing the USB device/interface and embedded `i2c_adapter`. `usb_algorithm` provides `.xfer = usb_xfer` and `.functionality = usb_func`; `usb_quirks` blocks zero-length reads because USB control transfers cannot validly issue them here. Firmware command constants include `CMD_I2C_IO`, `CMD_GET_STATUS`, `CMD_GET_FUNC`, and `CMD_SET_DELAY`.

## Control Flow
`i2c_tiny_usb_probe()` allocates state, stores it on the USB interface, configures adapter metadata, programs the firmware delay, and calls `i2c_add_adapter()`. `usb_xfer()` walks the message array, adds BEGIN/END bits to the first/last command, performs `usb_read()` or `usb_write()`, then reads adapter status and maps address NAK to `-ENXIO`. Disconnect removes the adapter and frees state.

## Dependencies
The driver depends on the USB core, I2C core, firmware command compatibility, and DMA-safe temporary buffers for `usb_control_msg()`. It uses `I2C_CLASS_HWMON` and a module parameter `delay`.

## Integration Points
USB matching binds the driver; I2C consumers see a normal adapter. `adapter->algo_data` points back to `struct i2c_tiny_usb`, and `adapter.dev.parent` links sysfs ownership to the USB interface.

## Risks
All transfer correctness depends on firmware status semantics and exact command IDs. `usb_read()` copies `len` bytes from the temporary buffer regardless of a short or failed transfer, so callers must check the returned byte count. Probe ignores the return value of `i2c_add_adapter()`, which could hide registration failure.

## Test/Build Signals
Build coverage requires USB and I2C enabled. Runtime signals are probe logs showing device version and adapter connection, `failure setting delay`, read/write/status errors, and `-ENXIO` on address NAK.
