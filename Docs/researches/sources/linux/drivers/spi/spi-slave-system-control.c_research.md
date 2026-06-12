# Research: sources/linux/drivers/spi/spi-slave-system-control.c

## Purpose
Implements a simple SPI slave protocol handler that receives two-byte commands and maps them to system power-state actions: reboot, poweroff, halt, or suspend. It is a reusable SPI target-side function driver rather than a hardware controller.

## Important APIs/data structures
`struct spi_slave_system_control_priv` holds the bound `spi_device`, a completion for termination, one `spi_transfer`, one `spi_message`, and a big-endian 16-bit command buffer. `spi_slave_system_control_submit()` initializes and submits the asynchronous message. `spi_slave_system_control_complete()` decodes the received command and calls kernel system-control APIs.

## Control flow
Probe allocates private state, points the transfer RX buffer at `cmd`, sets the transfer length to two bytes, submits an asynchronous SPI message, and stores driver data. On each successful completion, the callback converts the command with `be16_to_cpu()`, dispatches to `kernel_restart()`, `kernel_power_off()`, `kernel_halt()`, or `pm_suspend(PM_SUSPEND_MEM)`, logs unknown commands, and resubmits the next receive. If the message status is nonzero or resubmission fails, it logs termination and completes the `finished` completion. Remove calls `spi_target_abort()` and waits for the callback to terminate.

## Dependencies
Depends on SPI slave/target message APIs, completions, Linux reboot/poweroff/halt APIs, and suspend infrastructure. It assumes a target-capable SPI controller is underneath and that the remote master sends the exact two-byte command values in network byte order.

## Integration points
The driver registers as an SPI device driver named `spi-slave-system-control`. It can sit on top of any SPI target controller and exposes a command protocol to a remote SPI master. Removal integrates through the SPI target abort hook provided by the controller.

## Risks
The protocol has no authentication, framing beyond two bytes, replay protection, or rate limiting, so binding it to an exposed SPI bus grants power-control authority to the remote master. The completion callback performs potentially disruptive system actions in response to raw bus data. If `spi_async()` fails during resubmit, the handler stops accepting commands until reprobed.

## Test/build signals
Build coverage requires SPI slave support plus reboot and suspend APIs. Runtime signals include successful binding to a target controller, repeated two-byte receive/resubmit cycles, correct handling of unknown commands, graceful remove via `spi_target_abort()`, and controlled tests of suspend or reboot commands on suitable hardware.
