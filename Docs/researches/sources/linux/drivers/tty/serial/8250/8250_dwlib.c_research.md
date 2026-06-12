# Research: sources/linux/drivers/tty/serial/8250/8250_dwlib.c

## Purpose
Provides shared DesignWare 8250 helper logic for fractional divisor programming, termios handling, FIFO/capability discovery, and RS485 hardware or emulated support.

## Important APIs/Data Structures
Exports `dw8250_do_set_termios()` and `dw8250_setup_port()`. Uses `struct dw8250_port_data` from the header for CPR value, DLF size, and RS485 capability state. Defines extended DesignWare registers such as DLF, CPR, TCR, DE/RE enable, RAR/TAR, and LCR_EXT.

## Control Flow
Divisor helpers calculate integer and fractional divisor values and write DLF before normal 8250 divisor programming. RS485 setup detects hardware by probing `RE_EN`, configures DE/RE polarity and transfer mode, updates address filtering and destination addressing, or falls back to generic emulated RS485. Port setup reads CPR/UCV-style feature data, derives FIFO size and DLF width, sets capabilities, and assigns divisor/RS485 hooks.

## Dependencies
Depends on serial 8250 core helpers, bitfield macros, property APIs, device timing data, and extended MMIO helpers from `8250_dwlib.h`.

## Integration Points
Called by `8250_dw.c` during probe and termios changes. It populates fields consumed by generic 8250 code, including `rs485_config`, `rs485_supported`, `get_divisor`, `set_divisor`, FIFO capabilities, and LSR save masks.

## Risks
Extended register probing writes to hardware registers, so incorrect compatible data or access width can have side effects. RS485 address updates must avoid changing RAR while receiving. Fractional divisor size from CPR must be correct for accurate baud rates.

## Test/Build Signals
Runtime signals include detected FIFO sizes, valid fractional baud programming, hardware RS485 mode with address filtering, fallback emulated RS485, and correct behavior on big-endian vs little-endian MMIO through the header helpers.
