# Research: sources/linux/drivers/net/ppp/ppp_mppe.h

## Purpose
This header defines MPPE constants and macros used to translate between PPP CCP MPPE option bytes and internal option flags. It supports the MPPE backend in `ppp_mppe.c`.

## Important APIs/Data Structures
- `MPPE_PAD` declares the maximum frame growth padding advertised by the MPPE compressor backend.
- `MPPE_MAX_KEY_LEN` defines the largest supported MPPE key length, 16 bytes for 128-bit keys.
- `MPPE_OPT_*` flags represent internal option bits for 40-bit, 128-bit, stateful mode, unsupported 56-bit, MPPC, unknown D bit, unsupported aggregate bits, and unknown bits.
- `MPPE_C_BIT`, `MPPE_D_BIT`, `MPPE_L_BIT`, `MPPE_S_BIT`, `MPPE_M_BIT`, and `MPPE_H_BIT` model the wire-level MPPE/MPPC CCP option bits.
- `MPPE_OPTS_TO_CI(opts, ci)` builds a four-byte MPPE option field from internal flags.
- `MPPE_CI_TO_OPTS(ci, opts)` parses a four-byte MPPE option field into internal flags and marks unsupported or unknown bits.

## Control Flow
The header has no runtime control flow beyond macro expansion. `MPPE_OPTS_TO_CI` writes the H/stateless and S/L key-length bits into a caller-provided four-byte option buffer. `MPPE_CI_TO_OPTS` inspects the four-byte buffer, sets internal option flags, and records unsupported or unknown wire bits.

## Dependencies
- The macros assume callers provide pointer-like `ci` storage with at least four bytes and an assignable `opts` variable.
- `ppp_mppe.c` uses `MPPE_CI_TO_OPTS()` during compressor/decompressor initialization.

## Integration Points
- The constants must match MPPE CCP negotiation semantics expected by pppd and by `ppp_mppe.c`.
- `MPPE_PAD` is propagated into `struct compressor.comp_extra` so `ppp_generic.c` allocates enough transmit buffer space.

## Risks
- These are statement macros and evaluate pointer arguments directly; callers must pass valid mutable buffers.
- `MPPE_OPT_STATEFUL` is represented inversely on the wire through the H bit, so mistakes in option conversion can flip stateful/stateless behavior.
- Unsupported bits are parsed and flagged, but enforcement depends on caller policy outside this header.

## Test/Build Signals
- Build signal is inclusion by `ppp_mppe.c` without type or macro errors.
- Unit-style checks should round-trip 40-bit, 128-bit, stateful, stateless, unsupported, and unknown bit combinations through the conversion macros.
