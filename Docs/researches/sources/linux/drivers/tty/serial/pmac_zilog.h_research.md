# Research: sources/linux/drivers/tty/serial/pmac_zilog.h

## Purpose

`pmac_zilog.h` defines the shared state, inline register accessors, flags, baud conversion macros, and Zilog SCC register bit definitions used by `pmac_zilog.c`. It is the hardware contract for the PowerMac Z85c30/ESCC serial driver.

## Important APIs and Data Structures

`struct uart_pmac_port` wraps `struct uart_port` and adds the mate channel pointer, bus-specific device pointer, OF node or platform device pointer, port type, shadow register array `curregs[NUM_ZSREGS]`, flags, parity mask, previous status, MMIO control/data register pointers, and IRQ name.

Important inline APIs are `to_pmz()`, `pmz_get_port_A()`, `read_zsreg()`, `write_zsreg()`, `read_zsdata()`, `write_zsdata()`, and `zssync()`. `BRG_TO_BPS()` and `BPS_TO_BRG()` convert Zilog baud-rate-generator constants against `ZS_CLOCK`.

The header defines register indices `R0` through `R15` plus `R7P`, write-register bit masks, read-register status bits, interrupt-pending bits, `ZS_CLEARERR()`, `ZS_CLEARFIFO()`, and flag predicate macros such as `ZS_IS_CONS()`, `ZS_IS_IRDA()`, `ZS_IS_OPEN()`, and `ZS_TX_ACTIVE()`.

## Control Flow

This header does not define standalone control flow, but it controls how `pmac_zilog.c` sequences hardware access. Register accessors select a nonzero SCC register by writing the register number to the control port before reading or writing the control port. Data access uses the separate data register pointer. `zssync()` forces a control-port read for hardware synchronization.

The flag predicates drive conditional paths for console ownership, KGDB, channel A/B relationship, deferred register updates, transmit state, modem-status interest, IrDA/internal modem mode, resource ownership, open state, external clocking, and break detection.

## Dependencies

The header assumes kernel types such as `struct uart_port`, `struct device_node`, `struct macio_dev`, `struct platform_device`, `u8`, and MMIO helpers are available from the including C file. It depends on `CONFIG_PPC_PMAC` to choose macio/OF state versus platform-device state.

It does not include headers directly for those types; it is intended to be included after the relevant Linux and architecture headers in `pmac_zilog.c`.

## Integration Points

`pmac_zilog.c` uses this header for all SCC register programming, interrupt decoding, status interpretation, termios-to-register conversion, and port state tests. The `struct uart_pmac_port` layout is the bridge between Linux serial core and the Zilog-specific channel state.

The register constants correspond to SCC write/read registers, including RX/TX enablement, interrupt enables, baud generator setup, modem signals, break/error status, and channel interrupt-pending state.

## Risks

The register accessors depend on the SCC convention that writing a register number to the control register selects that register. Calling them with the wrong register or without required synchronization can affect later hardware operations. `ZS_CLEARFIFO()` blindly reads three bytes from the data register, which is suitable for this hardware FIFO depth but should not be generalized.

Flag bits are shared across multiple driver paths; using raw flag tests inconsistently can break console, IrDA, TX deferral, or open-state behavior. The header uses `volatile u8 __iomem *` pointers and low-level byte MMIO, so type or ordering changes can alter hardware semantics.

## Test and Build Signals

Build coverage should include both `CONFIG_PPC_PMAC` and non-PowerMac platform configurations to validate the conditional members of `struct uart_pmac_port`. Since the header is not standalone, compile validation comes through `pmac_zilog.c`.

Runtime signals are indirect: correct SCC register selection, RX/TX operation, interrupt decoding from R3, baud conversion, FIFO clearing, error clearing, console state, IrDA/external clock state, and channel-A mate lookup all confirm that the definitions in this header match driver expectations.
