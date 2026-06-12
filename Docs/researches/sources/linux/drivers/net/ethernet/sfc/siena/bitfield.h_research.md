# Research: sources/linux/drivers/net/ethernet/sfc/siena/bitfield.h

## Purpose
`bitfield.h` provides Siena driver macros for defining, extracting, populating, testing, and updating hardware register bitfields in DWORD, QWORD, and OWORD containers. It centralizes endian-aware register manipulation used by NIC, MCDI, event, descriptor, and register code.

## Important APIs/data structures
The file defines generic field metadata helpers such as `EFX_LOW_BIT()`, `EFX_WIDTH()`, and `EFX_HIGH_BIT()`, masks such as `EFX_MASK32()` and `EFX_MASK64()`, and formatted dump helpers for DWORD/QWORD/OWORD values.

Extraction macros include `EFX_EXTRACT_OWORD64()`, `EFX_EXTRACT_QWORD64()`, `EFX_EXTRACT_OWORD32()`, `EFX_EXTRACT_QWORD32()`, `EFX_EXTRACT_DWORD()`, and field wrappers such as `EFX_OWORD_FIELD()` and `EFX_DWORD_FIELD()`. Population and update macros include `EFX_POPULATE_OWORD()`, `EFX_POPULATE_QWORD()`, `EFX_POPULATE_DWORD()`, `EFX_ZERO_*`, `EFX_SET_*`, `EFX_SET_*_FIELD()`, `EFX_AND_*`, `EFX_OR_*`, and `EFX_INVERT_OWORD()`.

The code assumes register containers expose arrays such as `u32[]` or `u64[]` through members used by the macros. It selects 64-bit or 32-bit implementations based on `BITS_PER_LONG`.

## Control flow
There is no function-level runtime control flow. Macro expansion computes masks and shifts at compile time where possible and emits register field insert/extract expressions. Variadic `EFX_POPULATE_*_N` macros support multiple field/value pairs by expanding down to repeated insert operations.

## Dependencies
The macros rely on Linux fixed-width integer types, DMA address width, compile-time constants named with `_LBN` and `_WIDTH` suffixes, and the register container definitions included by driver code using this header.

## Integration points
Hardware access code uses this header to construct descriptors, parse events, and access register fields without hand-coded shifts. It integrates with generated or manually maintained register definitions whose field names match the `_LBN`/`_WIDTH` naming convention.

## Risks
Incorrect field metadata silently produces wrong masks or shifts. Some macros evaluate arguments multiple times, so callers should pass simple lvalues and values. Architecture-dependent 32-bit versus 64-bit implementations must produce identical results. Width-zero dummy fields and full-width masks are special cases that must remain correct to avoid undefined shifts.

## Test/build signals
Compilation catches missing `_LBN`/`_WIDTH` definitions and type errors in many macro uses. Runtime validation comes indirectly from hardware register programming, descriptor behavior, event decoding, and debug dumps matching expected DWORD/QWORD/OWORD values.
