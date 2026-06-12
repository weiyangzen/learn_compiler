# Research: sources/linux/drivers/media/usb/dvb-usb/af9005-script.h

## Purpose
This header contains a generated AF9005 demodulator initialization script extracted from a Windows driver. It is consumed by the AF9005 frontend initialization path to program a large set of hardware registers and bitfields.

## Important APIs/data structures
- `typedef struct { u16 reg; u8 pos; u8 len; u8 val; } RegDesc;` describes one bitfield write.
- `static RegDesc script[]` is the ordered initialization sequence used by `af9005_fe_init()`.
- Entries encode register address, bit position, bit length, and value; many are full-byte writes (`pos = 0`, `len = 8`), while others update packed hardware fields.

## Control flow
The header has no functions. During `af9005_fe_init()`, the frontend computes `scriptlen = sizeof(script) / sizeof(RegDesc)` and iterates in order, calling `af9005_write_register_bits()` for each entry. While iterating, the frontend also recognizes specific script registers to save the default FCW bytes and unplug-threshold values for later restoration during tuning.

## Dependencies
The script type uses kernel integer aliases (`u16`, `u8`) supplied by the including AF9005 frontend source. Register meanings are defined mostly in `af9005.h`, but many entries are raw addresses. The writer function and register mask behavior come from `af9005.c`.

## Integration points
The only direct integration point is `af9005-fe.c`. The script establishes baseline demodulator/AGC/FEC/DCA/transport settings that later frontend operations assume are present. Specific registers in the script feed `state->original_fcw` and original unplug-threshold fields, which `af9005_fe_set_frontend()` restores before each tune.

## Risks
- The table is generated from proprietary-driver data, so intent is opaque and many values are not independently documented.
- Ordering matters; reordering or deduplicating entries could change hardware state.
- Because it is a header with `static` data, every including translation unit would get a private copy; currently it is included only by `af9005-fe.c`.
- Raw addresses make mechanical validation against `af9005.h` incomplete.

## Test/build signals
Compilation validates only type availability and syntax. Runtime validation is hardware-oriented: `af9005_fe_init()` should finish the script loop without register write failures, saved FCW/unplug defaults should be nonzero/expected for known hardware, and subsequent tuning should lock after the script has been applied.
