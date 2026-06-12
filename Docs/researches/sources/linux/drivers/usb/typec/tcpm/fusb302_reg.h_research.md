# Research: sources/linux/drivers/usb/typec/tcpm/fusb302_reg.h

## Purpose
This header defines register addresses, bit masks, field constants, and TX FIFO tokens for the FUSB302 Type-C controller.

## Important APIs/Data Structures
- Register macros cover `SWITCHES0/1`, `MEASURE`, `CONTROL0-3`, interrupt masks, power/reset, status, interrupt, and FIFO registers.
- Bit macros describe CC pull-ups/downs, VCONN selection, measuring CC pins, host current, toggling modes, retry counts, interrupt causes, VBUSOK, comparator status, BC level, FIFO status, and reset controls.
- `enum fusb302_txfifo_tokens` defines token values used to build PD transmit FIFO packets.

## Control Flow
The header has no control flow. `fusb302.c` uses these constants to program I2C registers and encode/decode PD FIFO operations.

## Dependencies
It expects the including C file to provide common bit macros such as `BIT()`. It is private to the FUSB302 driver.

## Integration Points
All low-level FUSB302 register access in `fusb302.c` depends on this header. The FIFO token enum is essential for constructing SOP, PACKSYM, CRC, EOP, TXON, and TXOFF sequences for PD messages.

## Risks
Incorrect masks or token values directly affect electrical CC behavior and PD framing. The constants use raw numeric masks for some fields rather than `GENMASK()`, so field-width mistakes are less self-documenting.

## Test/Build Signals
Compilation of `fusb302.c` validates macro availability. Hardware tests should verify CC toggling, current advertisement, VCONN routing, PD TX/RX, hard reset, and interrupt-mask behavior.
