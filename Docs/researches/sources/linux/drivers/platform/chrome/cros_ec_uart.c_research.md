# Research: sources/linux/drivers/platform/chrome/cros_ec_uart.c

## Purpose
This file implements the serdev UART transport for a ChromeOS Embedded Controller. It translates EC host-command packets into UART writes, accumulates byte-stream responses from the serial callback, validates EC response headers and checksums, and registers the resulting `cros_ec_device` with the common Chrome EC core.

## Important APIs/Data Structures
The transport state is `struct cros_ec_uart`, which stores the serdev handle, ACPI-discovered baud rate, flow-control mode, IRQ, and a `struct response_info`. `response_info` is the per-command receive accumulator: it owns the destination buffer, maximum size, current size, expected response length, status, and wait queue.

Key functions are `cros_ec_uart_rx_bytes`, `cros_ec_uart_pkt_xfer`, `cros_ec_uart_acpi_probe`, `cros_ec_uart_probe`, and `cros_ec_uart_remove`. The driver supplies `cros_ec_uart_pkt_xfer` as `ec_dev->pkt_xfer`; legacy `cmd_xfer` is left unset.

## Control Flow
Probe allocates transport state and a Chrome EC device, fetches UART parameters and GPIO IRQ from ACPI resources, installs serdev receive callbacks, opens the serial device, applies baud and flow-control settings, then calls `cros_ec_register`.

For each EC command, `cros_ec_uart_pkt_xfer` prepares the TX packet with `cros_ec_prepare_tx`, points `response_info` at the EC input buffer, writes the bytes to serdev, and waits up to `EC_MSG_DEADLINE_MS`. The receive callback copies incoming chunks into that buffer, derives the expected length from `struct ec_host_response`, and wakes the waiter when the full packet arrives or an overflow occurs. The xfer path checks result size, checksum, copies payload into `ec_msg->data`, and invalidates `resp->data` before returning.

## Dependencies
The driver depends on serdev, ACPI serial-bus/GpioInt resources, Chrome EC protocol helpers, wait queues, and common suspend/resume hooks from `cros_ec_suspend` and `cros_ec_resume`. It has an OF compatible string but the implemented parameter discovery path is ACPI-specific.

## Integration Points
The registered `cros_ec_device` becomes the parent EC transport for higher-level ChromeOS EC clients. Its IRQ is provided to the common EC core, and the module binds to `google,cros-ec-uart` or ACPI `GOOG0019`.

## Risks
The receive path relies on one outstanding command and shared `response_info`; unexpected out-of-band UART data is dropped. A malformed EC header can set an expected length larger than the buffer, but the next callback detects overflow and reports `-EMSGSIZE`. Partial UART writes are converted to `-EIO`. The 500 ms timeout is a protocol tradeoff, especially around EC reboot timing.

## Test/Build Signals
Build with the Chrome EC protocol and serdev stack enabled. Useful tests cover ACPI resource parsing, UART open and baud configuration, fragmented response callbacks, response overflow, checksum failure, timeout, EC reboot delay, and suspend/resume through the common EC hooks.
