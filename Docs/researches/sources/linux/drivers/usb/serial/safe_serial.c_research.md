# Research: sources/linux/drivers/usb/serial/safe_serial.c

## Purpose
`safe_serial.c` implements the USB Safe Encapsulated Serial driver for Lineo SafeSerial devices. It wraps normal USB serial data with an optional 10-bit CRC trailer and optional full-packet padding, then unwraps and validates that encapsulation on receive.

## Important APIs/data structures
The driver registers `safe_device`, a one-port `struct usb_serial_driver` using `safe_process_read_urb`, `safe_prepare_write_buffer`, and `safe_startup`. Module parameters `safe` and `padded` control whether CRC encapsulation is used and whether writes are padded to the full endpoint packet size.

`id_table` matches CDC/Lineo interface descriptors through `MY_USB_DEVICE()`. `crc10_table`, `CRC10_INITFCS`, `CRC10_GOODFCS`, and `fcs_compute10()` implement the 10-bit FCS algorithm used by the safe encapsulation format.

## Control flow
During attach, `safe_startup()` rejects devices whose device class and interface descriptors do not match the Lineo SafeSerial protocol. It enables padded behavior automatically when the interface protocol advertises padded CRC mode.

On receive, `safe_process_read_urb()` returns immediately for empty URBs. If encapsulation is disabled, it forwards the whole URB payload to the tty flip buffer. If enabled, it requires at least a two-byte trailer, computes the CRC over the whole packet, rejects bad FCS values, derives the actual payload length from the trailer, rejects inconsistent lengths, then passes only the payload bytes to the tty layer.

On write, `safe_prepare_write_buffer()` drains bytes from `port->write_fifo` into the destination buffer, reserving two trailer bytes when safe mode is enabled. In padded mode it fills unused payload space with ASCII `0`; otherwise the packet length is payload plus trailer. It stores the payload count in the trailer, computes the CRC, merges the FCS bits into the trailer, and returns the USB transfer length.

## Dependencies
The file depends on the USB serial generic write path calling `prepare_write_buffer`, tty flip-buffer APIs, kfifo-backed `usb_serial_port` write buffering, and USB interface descriptor matching macros. It relies on `module_usb_serial_driver()` for registration with the USB serial core.

## Integration points
`safe_prepare_write_buffer()` is invoked by the generic USB serial write machinery after the core has accepted tty data into the port FIFO. `safe_process_read_urb()` replaces generic read processing to validate the device-specific frame format before data reaches the tty line discipline. `safe_startup()` is the policy boundary that prevents binding to devices that do not actually expose the SafeSerial interface protocol.

## Risks
The file-level `padded` module parameter is modified by `safe_startup()`, so one padded device can affect behavior for subsequent devices handled by the module. CRC or length failures drop entire received packets. The trailer stores the payload count shifted left by two bits, so packet sizes beyond the encodable range would be unsafe if endpoint sizes changed unexpectedly. Debug/info logging in the receive path can be noisy under normal traffic.

## Test/build signals
Build coverage should confirm the driver compiles with CRC table constants, module parameters, and generic USB serial buffer callbacks. Runtime validation should include safe and unsafe modes, padded and non-padded protocol IDs, malformed short packets, bad CRC rejection, inconsistent length rejection, and loopback-style write/read tests confirming that the trailer length and FCS are generated and stripped correctly.
