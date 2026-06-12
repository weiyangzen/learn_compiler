# Research: sources/linux/drivers/tty/serial/rsci.c

## Purpose
Implements Renesas RSCI support as a hardware-specific backend for the shared SH SCI serial core. It provides register definitions, RSCI-specific `uart_ops`, SCI port callbacks, OF data for RZ/G3E, RZ/G3L, and RZ/T2H variants, and optional early console setup.

## Important APIs/Data Structures
The file exports `of_rsci_rzg3e_data`, `of_rsci_rzg3l_data`, and `of_rsci_rzt2h_data`, each a `struct sci_of_data` consumed by the SH SCI core. `rsci_uart_ops` maps serial-core callbacks to RSCI helpers plus shared SCI functions such as `sci_startup`, `sci_shutdown`, `sci_pm`, and port resource callbacks. `rsci_port_ops` supplies low-level callbacks for register access, status clearing, TX/RX transfer, console write preparation/finish, RX trigger programming, and shutdown completion. Port parameters define FIFO sizes, overrun status, sampling masks, and error-clear masks.

## Control Flow
The SH SCI core owns probe and calls through the exported OF data. `rsci_set_termios()` normalizes character size to CS7/CS8, configures parity/stop bits/noise filter, chooses an SCI clock using `sci_scbrr_calc()`, resets FIFOs, configures FIFO mode and RX trigger, updates hard-flow state, clears pending flags, enables RX, and then enables modem-status GPIO handling when requested. `rsci_start_tx()` enables transmit interrupt and transmitter together; `rsci_transmit_chars()` writes TDR while FIFO room exists and disables TIE when drained. `rsci_receive_chars()` drains the RDR FIFO into the tty flip buffer, maps RDR FIFO parity/framing flags, clears data-ready flags, and performs a dummy read/clear fallback when tty buffers are full.

## Dependencies
Depends on the shared SH SCI framework through `linux/serial_sci.h`, `sh-sci-common.h`, and `MODULE_IMPORT_NS("SH_SCI")`. It also uses serial core, tty flip buffers, mctrl GPIO helpers, bitfield helpers, MMIO accessors, and optional `CONFIG_SERIAL_SH_SCI_EARLYCON`.

## Integration Points
The main integration is not a standalone platform driver; it is the exported `sci_of_data` used by SH SCI matching code outside this file. Early console declarations bind `renesas,r9a08g046-rsci`, `renesas,r9a09g047-rsci`, and `renesas,r9a09g077-rsci` to `scix_early_console_setup()` with the appropriate OF data. Hardware flow control is integrated through SCI flags plus mctrl GPIO fallback.

## Risks
The file relies on shared SCI structures and helper contracts; changes to `struct sci_port`, port params, or callback semantics can break RSCI without local compiler errors if fields are conditionally built. Only 7- and 8-bit async data are supported; 9-bit data is explicitly not supported in RX. Clock selection currently uses the functional clock calculation path in this file. FIFO and common flag clearing order is important to avoid stale DR/RDRF conditions or receive lockups when tty buffers are full.

## Test/Build Signals
Build coverage requires SH SCI support and the RSCI objects linked with the common SCI driver. Runtime validation should include OF probe through each exported data variant, early console for all three compatibles, baud setup with nonzero clock rates, CS7/CS8/parity/stop-bit modes, RX trigger configuration, TX interrupt enable/disable, RX FIFO error accounting, break control, mctrl GPIO status, hardware CTS/RTS behavior, and suspend/shutdown paths that clear CCR0.
