# Research: sources/linux/drivers/usb/serial/iuu_phoenix.c

## Purpose
This file implements the USB serial driver for the Infinity USB Unlimited Phoenix smartcard programmer/reader. It exposes one tty-like serial port while driving a command protocol for UART enable/disable, card reset, clock generation, baud/parity changes, LED activity, card-detect status, and VCC selection.

## Important APIs and Data Structures
The driver registers `iuu_device`, a one-port `struct usb_serial_driver` with one bulk IN and one bulk OUT endpoint, 512-byte bulk buffers, custom open/close/write/read-bulk callback, termios setup, modem-control callbacks, and port probe/remove. The USB ID table matches `IUU_USB_VENDOR_ID` and `IUU_USB_PRODUCT_ID` from `iuu_phoenix.h`.

`struct iuu_private` is the per-port state: a spinlock, line/modem status, reset request flag, polling counter, queued write buffer and length, command scratch buffer, current response length, VCC value, boost percentage, and selected clock. Module parameters control LED randomization (`xmas`), overclock boost, card clock mode, card-detect mapping mode, and default VCC.

Important helper APIs include `bulk_immediate()` and `read_immediate()` for synchronous bulk command/read operations, `iuu_led()` and LED callback helpers, `iuu_clk()` for programming the frequency generator over I2C-like device commands, `iuu_uart_on()` and `iuu_uart_off()`, `iuu_uart_baud()` and `iuu_set_termios()` for tty speed/parity mapping, `iuu_status()` and status callbacks for card presence, `iuu_reset()` for smartcard reset sequencing, and `iuu_vcc_set()` plus the `vcc_mode` sysfs attribute for voltage selection.

## Control Flow
`iuu_port_probe()` allocates private state, a 256-byte scratch buffer, a 256-byte queued write buffer, initializes VCC and locking, stores the private pointer, and creates `vcc_mode`. Remove deletes the sysfs file and frees those buffers. `iuu_init_termios()` sets a default 9600 8-data-bit/even-parity/two-stop-bit CLOCAL raw-style termios.

Open clears endpoint halts, resets the polling counter, sends an enabling control message through the `SOUP` macro, sets LED state, enables the device UART at a default 9600/even setting, clamps boost to at least 100, programs the selected clock mode, sets initial baud based on boost and clock mode, maps the selected card-detect mode to `iuu_cardin`/`iuu_cardout`, flushes the UART, and starts the polling loop by sending `IUU_UART_RX` through the write URB with `read_rxcmd_callback()`. If that submission fails, it closes the port.

The asynchronous poll loop alternates command and read URBs. `read_rxcmd_callback()` submits a bulk read that lands in `iuu_uart_read_callback()`. That callback treats a one-byte response as the available data length; if positive, it calls `iuu_read_buf()` and `read_buf_callback()` pushes payload to the tty flip buffer before turning on activity LED and resuming RX. Every 100 polls it calls `iuu_status()` to refresh card-detect status. If `priv->reset` is set by `iuu_tiocmset()` seeing RTS asserted, it sends a reset sequence. If queued tty write data exists, `iuu_bulk_write()` wraps it in an escape/TX command and submits it. Otherwise it turns activity LED off and sends another RX command.

`iuu_uart_write()` only appends data to the private 256-byte write queue under the spinlock; actual USB transfer happens later in the poll loop. `iuu_set_termios()` maps tty parity/mark/space/stop-bit choices into IUU protocol bits, applies the boost percentage to the requested speed, calls `iuu_uart_baud()`, then restores unsupported hardware bits from the old termios and re-encodes the accepted speed/parity/data-size fields. Close disables the UART, kills read/write URBs, and sets the LED to a final state.

## Dependencies
The file depends on the Linux USB serial core, tty/termios APIs, tty flip buffers, bulk URBs, synchronous `usb_bulk_msg()`, endpoint halt clearing, USB control messaging, spinlocks, sysfs device attributes, module parameters, random bytes for the optional LED mode, and command definitions from `iuu_phoenix.h`.

## Integration Points
TTY users interact through open, close, write, termios, and modem-control ioctls. `TIOCM_RTS` is repurposed as a card reset trigger, while `tiocmget` reports card presence according to the `cdmode` mapping. The `vcc_mode` sysfs attribute lets userspace select 3 V or 5 V and sends `IUU_SET_VCC`. Module parameters tune clock generation and card-detect semantics, and the command protocol integrates USB bulk transfers with device-side UART, LED, status, and clock registers.

## Risks
The read/write engine is a hand-rolled polling state machine sharing the same read and write URBs across commands, status checks, LED updates, resets, and data transfer; missing error recovery can stop the loop after a failed URB. The tty write path buffers at most 256 bytes and relies on later polling to flush, so sustained writes can be short or delayed. `iuu_clk()` contains complex integer search and register programming for arbitrary clock values and can be sensitive to overflow, truncation, and invalid boost settings. Several callbacks ignore `usb_submit_urb()` failures. Global `iuu_cardin` and `iuu_cardout` are set during open, so multiple devices with different `cdmode` expectations would share those mappings. `vcc_default` is not validated until sysfs writes, so invalid module values can enter private state.

## Test and Build Signals
Build coverage requires `iuu_phoenix.h`, USB serial, sysfs, tty, and random APIs. Runtime signals include successful probe allocation and `vcc_mode` creation, open-time UART enable/clock/baud setup, continuous RX polling, payload delivery through tty flip buffers, queued write flushing through `IUU_UART_ESC`/`IUU_UART_TX`, reset when RTS is asserted, periodic status updates changing `tiocmget`, sysfs VCC writes accepting only 3 or 5, termios parity/stop/speed changes reflected in device commands, and clean close with URB cancellation and UART disable. Negative tests should cover URB submission failures, invalid baud outside 1200-230400, invalid parity/stop combinations, and disconnect during the polling loop.
