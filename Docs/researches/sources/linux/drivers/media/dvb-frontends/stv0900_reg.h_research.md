# Research: sources/linux/drivers/media/dvb-frontends/stv0900_reg.h

## Purpose

`stv0900_reg.h` is the register and bit-field map for the STV0900 satellite demodulator driver. It gives the C driver symbolic names for the STV0900 global registers, per-demodulator registers, tuner-control registers, DiSEqC registers, FEC/packet-delimiter registers, and transport-stream status/configuration registers. The file is declarative: it contains address constants, encoded field constants, a small amount of demodulator-dependent address indirection, and final register/field counts.

The header's main role is to let the procedural driver code use names such as `DMDISTATE`, `CFRINIT1`, `HEADER_MODE`, `PKTDELIN_LOCK`, and `TSFIFO_LINEOK` instead of hard-coded numeric addresses and masks. In this work item, `stv0900_sw.c` is a direct consumer of many of these aliases during acquisition, lock validation, blind search, and tracking optimization.

## Important APIs/Data Structures

- `extern s32 shiftx(s32 x, int demod, s32 shift);` declares the only function interface in this header. The matching implementation in `stv0900_sw.c` returns `x - shift` for demodulator 1 and `x` otherwise.
- `REGx(x)` and `FLDx(x)` are address-selection macros that call `shiftx(x, demod, 0x200)` and `shiftx(x, demod, 0x2000000)`. They assume the caller has a visible local variable named `demod`; this is a hidden contract shared by the driver functions.
- `R0900_*` macros encode register addresses. Examples include global registers such as `R0900_MID`, `R0900_IRQSTATUS*`, `R0900_I2CCFG`, common FEC registers near the end of the file, and many per-path `R0900_P1_*`/`R0900_P2_*` registers.
- `F0900_*` macros encode fields as packed constants combining register address and field mask/position information. Driver helper functions such as `stv0900_get_bits()` and `stv0900_write_bits()` consume these field constants.
- Short aliases such as `DMDISTATE`, `CFRINIT1`, `CFRINIT0`, `AGC2I1`, `SYMB_FREQ3`, `HEADER_MODE`, `RST_HWARE`, and `TSFIFO_LINEOK` wrap P1 definitions with `REGx()` or `FLDx()` so the same source code can target P1 or P2 based on `demod`.
- `STV0900_NBREGS` and `STV0900_NBFIELDS` summarize the table size as 723 registers and 1420 fields.

The largest logical groups in the header are:

- Global chip, IRQ, I2C, GPIO, output, FSK, and transport stream definitions near the front and tail.
- DiSEqC and I2C repeater definitions for P1/P2 paths, with explicit aliases like `I2CRPT`, `DISTXCTL`, `DISRXCTL`, `TX_IDLE`, and `FIFO_BYTENBR`.
- Demodulator acquisition and status definitions around the P1 demod block, including `DEMOD`, `DSTATUS`, `DMDCFGMD`, `DMDISTATE`, `HEADER_MODE`, `CORRELABS`, `AGC2*`, `CAR*`, `CFR*`, `TMG*`, and `SFR*`.
- DVB-S2 physical-layer, modcod, equalizer, carrier loop, and tuner-control definitions such as `PLHMODCOD`, `ACLC2S2Q`, `MODCODLST*`, `EQUALCFG`, `FFECFG`, and `TNR*`.
- Viterbi, packet delimiter, transport stream, and error-meter definitions such as `FECM`, `VTH12`, `VIT_CURPUN`, `LOCKEDVIT`, `PKTDELIN_LOCK`, `TSFIFO_LINEOK`, `ERRCTRL1`, `ERRCTRL2`, and `FBERCPT4`.

## Control Flow

This header does not implement runtime control flow, but it does participate in control-flow decisions through symbolic register access:

1. Callers pass register aliases to `stv0900_read_reg()`/`stv0900_write_reg()` and field aliases to `stv0900_get_bits()`/`stv0900_write_bits()`.
2. Aliases using `REGx()` or `FLDx()` invoke `shiftx()` at expression evaluation time.
3. `shiftx()` uses the current demodulator index to select the P1 or P2 register/field encoding.
4. The resulting constants drive hardware state transitions and lock/status checks in code such as `stv0900_sw.c`.

Because `REGx()` and `FLDx()` depend on an unqualified `demod` symbol, the apparent macro expansion is only valid inside functions that use that exact local variable name. This makes the header concise but couples it tightly to caller naming.

## Dependencies

- Depends on Linux integer types through the including translation unit for `s32`.
- Depends on the `shiftx()` implementation being linked into the same driver. In this subset, `stv0900_sw.c` provides it.
- Depends on external register helper semantics for decoding `F0900_*` constants; the helpers are not defined in this header.
- Depends on driver-wide demodulator numbering conventions: demodulator 1 is reached by subtracting fixed offsets from P1 register/field constants.

The header does not include other headers itself beyond its include guard, so type availability is supplied by the include order in C files such as `stv0900_sw.c`.

## Integration Points

- `stv0900_sw.c` uses this header heavily for acquisition and tracking: `CFR*` for carrier offsets, `AGC2*` for signal presence, `SFR*`/`TMG*` for symbol-rate and timing loops, `HEADER_MODE` for standard detection, `LOCKEDVIT`/`PKTDELIN_LOCK`/`TSFIFO_LINEOK` for lock validation, and `ERRCTRL*`/`FBERCPT4` for post-lock error metering.
- Other STV0900 driver files can share the same aliases for initialization, tuner setup, DiSEqC, modcod filtering, status reporting, and metrics.
- The P1/P2 aliases are an integration bridge between dual-demodulator hardware and mostly single-path driver logic. Procedural code can use `DMDISTATE` instead of selecting `R0900_P1_DMDISTATE` or a P2 equivalent manually.
- The `STV0900_NBREGS`/`STV0900_NBFIELDS` constants likely integrate with register-table validation, initialization tables, or debug code elsewhere in the driver.

## Risks

- The `REGx()`/`FLDx()` macros silently require a local `demod` variable. Using them in a scope without that name, or with a different semantic value, causes compile failures or wrong register selection.
- Numeric register and field constants are opaque and not type-checked. A register macro can be passed where a field macro is expected unless helper signatures prevent it.
- The demodulator-1 offset logic is centralized in `shiftx()`, so any incorrect offset or mismatched P1/P2 layout affects many aliases at once.
- Some aliases are special cases rather than simple `REGx()`/`FLDx()` conversions, for example DiSEqC and I2C repeater macros with smaller offsets. These are easy to break during mechanical edits.
- The table is large and hardware-specific; copy/paste mistakes are hard to detect through ordinary unit tests and usually require hardware behavior, register dump comparison, or known-good initialization traces.

## Test/Build Signals

- A compile of the STV0900 driver is the first signal: missing `demod` scope, missing `shiftx()`, or malformed macro constants will fail during compilation of consumers.
- Runtime smoke signals come from acquisition paths that exercise many aliases: carrier lock, FEC lock, and TS FIFO line status in `stv0900_sw.c`.
- Dual-demodulator testing is important because `shiftx()` only changes constants for `demod == 1`; single-demodulator tests may not catch P2 offset regressions.
- Useful hardware-level checks include reading chip ID/release through `R0900_MID`, verifying AGC/timing/carrier counters update, confirming `HEADER_MODE` transitions, and checking `PKTDELIN_LOCK`/`TSFIFO_LINEOK` after lock.
- No standalone build or test was run for this research file; the source inspected is a header-only constant map with behavior validated indirectly through driver consumers.
