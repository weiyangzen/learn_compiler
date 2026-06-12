# Research: sources/linux/drivers/comedi/drivers/ni_labpc_regs.h

## Purpose
This header centralizes the Lab-PC register map and bit definitions shared by the Lab-PC common core and optional ISA-DMA helper. It is the local hardware contract for command/status register programming.

## Important APIs/data structures
- Defines the full 8-bit register map, including `STAT1_REG`, `CMD1_REG` through `CMD6_REG`, FIFO control/data registers, DAC registers, timer clear, DIO base, counter bases, EEPROM/calibration serial control, and interval counter registers.
- Defines status bits such as `STAT1_DAVAIL`, `STAT1_OVERRUN`, `STAT1_OVERFLOW`, `STAT2_PROMOUT`, `STAT2_OUTA1`, and `STAT2_FIFONHF`.
- Defines command bits used throughout the family, including channel/range selection, scan enable, trigger mode bits, DMA/interrupt enables, analog reference/polarity selection, DAC unipolar selection, and serial EEPROM/caldac signaling.

## Control flow
The header contains no executable logic, but it drives most hardware control flow in `ni_labpc_common.c`:
- AI setup writes `CMD1`, `CMD2`, `CMD4`, and sometimes `CMD6`.
- IRQ handling interprets `STAT1`/`STAT2`.
- DMA support uses `CMD3` and `DMATC_CLEAR_REG`.
- EEPROM and caldac serial I/O use `CMD5` and `STAT2_PROMOUT`.

## Dependencies
- Shared by at least `ni_labpc_common.c` and `ni_labpc_isadma.c`.
- Uses only generic kernel bit macros and no higher-level logic.

## Integration points
- This file is the single source of truth for Lab-PC register offsets in the listed subset.
- Its definitions let the same common logic target ISA and MMIO transports by varying only the byte accessor functions.

## Risks
- Because many registers alias by read/write direction, misuse of the wrong accessor path can produce silent corruption.
- Comments indicate `CMD4_REG` is “Command 3 reg,” which looks like a stale comment and can mislead maintenance even though the offset is correct.

## Test/build signals
- Build signal: simple guarded header with no conditional compilation.
- There are no tests in a register header; the main signal is whether the common and DMA code compile and manipulate consistent offsets/bit names.
