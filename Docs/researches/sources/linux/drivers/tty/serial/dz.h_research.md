# Research: sources/linux/drivers/tty/serial/dz.h

## Purpose
This header defines the DECstation DZ serial hardware register bits, line identifiers, baud encodings, and register offsets consumed by `dz.c`.

## Important APIs and Data Structures
The header contains macros rather than C data structures. It defines control/status bits such as `DZ_TRDY`, `DZ_TIE`, `DZ_RDONE`, `DZ_RIE`, `DZ_MSE`, and `DZ_CLR`; receive status bits such as `DZ_DVAL`, `DZ_OERR`, `DZ_FERR`, `DZ_PERR`, and software `DZ_BREAK`; line extraction helpers `LINE(x)` and `UCHAR(x)`; transmit and modem line-control bits; line parameter bits for character size, stop bits, parity, baud, and RX enable; and register offsets `DZ_CSR`, `DZ_RBUF`/`DZ_LPR`, `DZ_TCR`, and `DZ_MSR`/`DZ_TDR`.

## Control Flow
The header has no executable flow. It defines how `dz.c` interprets hardware status and composes writes to the line parameter, control/status, transmit-control, and data registers.

## Dependencies
There are no external includes beyond the include guard. The definitions depend on the DZ hardware layout where some offsets are read/write aliases, such as `DZ_RBUF` and `DZ_LPR` at `0x08`, and `DZ_MSR` and `DZ_TDR` at `0x18`.

## Integration Points
`dz.c` uses these macros in RX demultiplexing, TX line enable/disable, modem-control handling, baud encoding, break control, reset, termios programming, console polling, and shared interrupt dispatch. `DZ_NB_PORT` sets the driver’s four-port shape, and `DZ_WAKEUP_CHARS` controls transmit wakeup thresholds.

## Risks
The header encodes hardware-specific register aliases and line assignments, so misuse of read versus write semantics can target the wrong function at the same offset. The baud table only covers fixed hardware rates through 9600. `DZ_BREAK` is a software flag placed in the receive-status bit space and must not be treated as a hardware bit.

## Test and Build Signals
Build validation is indirect through successful compilation of `dz.c`. Runtime validation appears as correct line demultiplexing through `LINE()`, correct received character extraction through `UCHAR()`, valid LPR writes for termios-selected baud and frame format, and expected TX/modem behavior for the four DZ line masks.
