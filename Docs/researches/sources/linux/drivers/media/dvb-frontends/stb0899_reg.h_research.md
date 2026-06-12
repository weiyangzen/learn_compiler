# Research: sources/linux/drivers/media/dvb-frontends/stb0899_reg.h

## Purpose
`stb0899_reg.h` is the register map and bitfield definition header for the STB0899 demodulator. It assigns numeric addresses, masks, offsets, widths, S2 base addresses, and S2 register offsets used by the driver and algorithms.

## Important APIs and Data Structures
- Normal S1 register address macros such as `STB0899_DEV_ID`, `STB0899_VSTATUS`, `STB0899_TSTRES`, `STB0899_I2CRPT`, `STB0899_GPIOxxCFG`, and DiSEqC/status/control registers are used by `stb0899_drv.c` and `stb0899_algo.c`.
- For each bitfield, the header generally defines a mask, `STB0899_OFFST_<field>`, and `STB0899_WIDTH_<field>`. These are consumed by `STB0899_GETFIELD()` and `STB0899_SETFIELD_VAL()` from `stb0899_priv.h`.
- S2 register definitions include base address macros such as `STB0899_BASE_*` and offset macros such as `STB0899_OFF0_*`, enabling `_stb0899_read_s2reg()` and `stb0899_write_s2reg()` to address indirect DVB-S2 demod/FEC registers.
- Device selectors `STB0899_S2DEMOD` and `STB0899_S2FEC` identify the S2 demodulator and FEC indirect address spaces.

## Control Flow
This header has no executable control flow. Its macros are expanded throughout initialization, acquisition, status, DiSEqC, I2C repeater, GPIO, and statistics paths. For example, status reads combine register values with field macros for Viterbi, UWP/CSM, and packet-delineator lock; S2 algorithms use base/offset pairs for BTR, CRL, UWP, CSM, equalizer, and FEC registers.

## Dependencies
The file is self-contained as a macro map but is meaningful only with `stb0899_priv.h` bitfield macros and the S2 register access helpers in `stb0899_drv.c`. It must remain synchronized with STB0899 hardware documentation and with field names used in code.

## Integration Points
All STB0899 C files integrate through this header. `stb0899_cfg.h` uses its register/base/offset macros to build init tables. `stb0899_drv.c` uses it for device ID, clock, GPIO, DiSEqC, repeater, and status registers. `stb0899_algo.c` uses it for acquisition and tracking loop programming.

## Risks
- A wrong mask, offset, width, address, or S2 base/offset definition can silently corrupt unrelated hardware fields.
- The `STB0899_GETFIELD` macro computes `(1 << width)`, so invalid widths can overflow or produce undefined behavior.
- Names are used through token-pasting macros; renaming or partial definitions can break builds in non-obvious ways.
- Because this is a dense hardware map, mechanical edits should be treated as high risk without hardware validation.

## Test and Build Signals
Build validation is strong: missing or misspelled macros break `stb0899_drv.c`, `stb0899_algo.c`, or `stb0899_cfg.h`. Runtime validation must cover register-heavy flows: device ID read, init table writes, I2C repeater toggling, DiSEqC FIFO status, DVB-S Viterbi status, DVB-S2 UWP/CSM/FEC status, and S2 BTR/CRL/equalizer programming. Hardware lock behavior is the practical end-to-end signal that register definitions remain coherent.
