# Research: sources/linux/drivers/tty/serial/sunzilog.h

## Purpose
This header defines the Zilog channel layout, register numbers, baud-rate conversion macros, and bit masks used by `sunzilog.c` for Z8530/ESCC serial hardware.

## Important APIs and Data Structures
`struct zilog_channel` models the control and data byte registers with padding, and `struct zilog_layout` places channel B before channel A as the hardware exposes them. `NUM_ZSREGS` and `R7p` define the cached register array shape. `BRG_TO_BPS()` and `BPS_TO_BRG()` convert baud generator constants. The remaining definitions cover Zilog write registers R0-R15, read-register status bits, interrupt-pending bits, ESCC extensions, modem-control bits, and legacy helper macros.

## Control Flow
There is no executable flow in the header. The driver uses the register constants to load the hardware in `__load_zsregs()`, poll status in RX/TX paths, compute baud rates in termios and mouse-baud changes, reset interrupts, clear errors, and configure modem, parity, stop-bit, and FIFO behavior.

## Dependencies
The header assumes kernel integer types and byte MMIO access helpers are available from the including implementation. Its layout and constants are coupled to the Zilog SCC/ESCC register protocol and the Sun memory layout where channel B precedes channel A.

## Integration Points
`sunzilog.c` includes this header as its hardware contract. The `struct zilog_layout` size is used during Open Firmware MMIO mapping, while the register constants populate `curregs[]` in each `uart_sunzilog_port`.

## Risks
The register protocol uses indirect control-register selection, so incorrect register numbers or bit masks can corrupt unrelated hardware state. Some definitions overlap by design, such as CCR aliases and read/write meanings, which requires context-specific use. The channel order in `struct zilog_layout` is non-obvious but critical for correct channel mapping. Legacy macros use `sbus_readb/writeb` names and are not used by the current file, so they can mislead maintainers.

## Test and Build Signals
Build signals are successful compilation of `sunzilog.c` with all constants available. Runtime validation is indirect through correct channel mapping, baud-rate programming, RX/TX interrupts, ESCC FIFO enablement, modem status, break handling, and console output on Zilog hardware.
