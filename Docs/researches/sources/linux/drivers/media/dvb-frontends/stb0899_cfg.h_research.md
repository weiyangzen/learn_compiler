# Research: sources/linux/drivers/media/dvb-frontends/stb0899_cfg.h

## Purpose
`stb0899_cfg.h` provides default STB0899 DVB-S2 demodulator/FEC and test-register initialization tables plus DVB-S2 acquisition constants. It is data-centric: it does not define functions, but its arrays are intended to populate `struct stb0899_config` fields consumed by `stb0899_drv.c`.

## Important APIs and Data Structures
- `stb0899_s2_init_2[]` is a large `struct stb0899_s2_reg` table for S2 demodulator initialization. It writes demod status, CRL/BTR, AGC, decimator, anti-alias, equalizer, UWP, CSM, acquisition, and TP buffer defaults.
- `stb0899_s2_init_4[]` is a `struct stb0899_s2_reg` table for S2 FEC initialization, including LDPC/BCH block parameters, iteration scale, input mode, and error accumulation defaults.
- `stb0899_s1_init_5[]` is a `struct stb0899_s1_reg` table for test/register cleanup ending with `STB0899_GHOSTREG`.
- Each table is sentinel-terminated: S2 tables use `{ 0xffff, 0xffffffff, 0xffffffff }`, and the S1 table uses `{ 0xffff, 0xff }`.
- Constants such as `STB0899_DVBS2_ESNO_AVE`, `STB0899_DVBS2_UWP_THRESHOLD_ACQ`, `STB0899_DVBS2_BTR_NCO_BITS`, and `STB0899_DVBS2_LDPC_MAX_ITER` provide recommended algorithm parameters.

## Control Flow
The tables are consumed by `stb0899_init()` in `stb0899_drv.c` through the active `struct stb0899_config`: `init_s2_demod` entries are written to S2 demod address space, `init_s2_fec` entries are written to S2 FEC address space, and `init_tst` entries are written as normal S1 registers. The constants are typically copied into board-specific config fields, then read by `stb0899_algo.c` during DVB-S2 UWP, BTR, CRL, and LDPC setup.

## Dependencies
This header depends on `struct stb0899_s1_reg`, `struct stb0899_s2_reg`, and register macros from `stb0899_drv.h`/`stb0899_reg.h` being visible before inclusion. It is guarded by `__STB0899_CFG_H`.

## Integration Points
Board configuration code can reference these static tables when constructing a `struct stb0899_config` for `stb0899_attach()`. The tables bridge static recommended hardware defaults to the runtime initialization loops in `stb0899_drv.c`.

## Risks
- Because the arrays are `static const` in a header, each translation unit that includes this file receives a private copy.
- Register values are opaque hardware constants; accidental edits may produce subtle acquisition failures.
- Sentinel correctness is essential. A missing sentinel would make `stb0899_init()` overrun the table.
- The file assumes register macros exist; include ordering matters.

## Test and Build Signals
Build coverage should include at least one translation unit that includes this header after the STB0899 register/type headers. Runtime signals are successful `stb0899_init()` completion through all configured tables, accessible S2 demod/FEC registers after clocks are enabled, and DVB-S2 lock behavior using the ESNO/UWP/BTR/CRL/LDPC constants supplied from board config.
