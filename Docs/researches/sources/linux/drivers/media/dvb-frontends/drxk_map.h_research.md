# Research: sources/linux/drivers/media/dvb-frontends/drxk_map.h

## Purpose

`drxk_map.h` is the DRX-K register map used by the hard driver. It defines symbolic addresses, bit masks, bit positions, and literal command values for the demodulator's major hardware blocks: audio, FEC, IQM, OFDM, QAM, SCU RAM, SIO host interface, bootloader, pad ring, GPIO, and clock/power control.

The file contains no executable code; its value is in keeping register programming readable and centralized.

## Important APIs and Data Structures

- Address macros ending in `__A` identify register or RAM locations, such as `FEC_COMM_EXEC__A`, `IQM_FS_RATE_OFS_LO__A`, `OFDM_SC_RA_RAM_CMD__A`, `QAM_COMM_EXEC__A`, `SCU_RAM_COMMAND__A`, and `SIO_CC_PWD_MODE__A`.
- Mask macros ending in `__M` identify bitfields, such as MPEG polarity bits, AGC disable/invert bits, OFDM lock bits, QAM lock result values, and power mode fields.
- Bit-position macros ending in `__B` identify shift positions for fields such as transport data drive strength, IQM midtap selection, and OFDM echo thresholds.
- Literal command and state values define stopped/active states, OFDM SC commands, SCU demod commands, SIO host-interface commands, bootloader modes, power levels, and GPIO pad states.
- The address groups correspond closely to helper groups in `drxk_hard.c`: FEC output control, IQM analog/filter chain, OFDM control and lock tracking, QAM control and loop coefficients, SCU command RAM, SIO host interface, SIO bootloader, and pad/UIO configuration.

## Control Flow

The header has no runtime control flow. In practice, it drives control flow indirectly because `drxk_hard.c` branches on register results and writes command values defined here. Examples include:

- Host-interface commands write `SIO_HI_RA_RAM_CMD__A` with reset, config, or bridge-control command values.
- SCU demod commands combine `SCU_RAM_COMMAND_STANDARD_QAM` or `SCU_RAM_COMMAND_STANDARD_OFDM` with reset, set-env, set-param, start, get-lock, or stop values.
- OFDM lock status is interpreted from `OFDM_SC_RA_RAM_LOCK__A` masks.
- QAM lock status is interpreted from `SCU_RAM_QAM_LOCKED_LOCKED_*` thresholds.
- MPEG and power-control flows depend on FEC output-control, SIO clock, and SIO pad macros.

## Dependencies

- This header depends only on the C preprocessor. It intentionally avoids type declarations and function prototypes.
- It is included by `drxk_hard.h`, which makes the map visible to `drxk_hard.c`.
- Register values must match the DRX-K silicon and firmware expectations used by the implementation.

## Integration Points

- Every low-level `read16`, `read32`, `write16`, `write32`, and `write_block` call in `drxk_hard.c` depends on these macros for target addresses and bit encodings.
- Firmware, bootloader, and ROM-table loading helpers use `SIO_BL_*` and IQM/OFDM/QAM target addresses from this file.
- DVB-C/DVB-T setup helpers use this map to configure channel filters, AGC loops, OFDM parameters, QAM constellation coefficients, MPEG TS output, and status counters.
- Error-counter and statistics reporting depends on FEC and OFDM/QAM measurement register macros defined here.

## Risks

- Incorrect numeric values in this header are high impact because the driver performs raw register writes with little semantic validation.
- Macro names encode width and meaning conventions informally. The implementation must know whether a register should be accessed as 16-bit or 32-bit.
- Some values are used as ordered thresholds rather than bit masks, especially QAM lock-state constants. Misclassifying them can break lock reporting.
- Because this map is large and flat, accidental duplicate or stale definitions can be hard to detect without hardware tests.

## Test and Build Signals

- Build validation is mainly compile-time: all macros referenced by `drxk_hard.c` must resolve.
- Hardware tests should verify each macro group through behavior: host-interface bridge control, power mode transitions, bootloader operations, OFDM and QAM locks, MPEG output, AGC strength reporting, and error-counter reads.
- Register map changes should be reviewed against vendor documentation or known-good driver revisions and then exercised on both DVB-C and DVB-T paths.
