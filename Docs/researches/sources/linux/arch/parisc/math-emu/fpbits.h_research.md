# Research: sources/linux/arch/parisc/math-emu/fpbits.h

## Purpose
Provides portable 32-bit bitfield extraction and deposit macros used by the PA-RISC floating-point emulation headers and arithmetic code.

## Important APIs/Data Structures
Core macros: `Bitfield_extract`, `Bitfield_signed_extract`, `Bitfield_mask`, and `Bitfield_deposit`.
Configuration constants: `HOSTWDSZ`, with comments documenting assumptions about 32-bit integers and bit numbering from the most significant bit.

## Control Flow
This is a pure macro header, so its "flow" is compile-time expansion. Callers supply start/length coordinates and the macros synthesize shifts and masks to read or rewrite subfields inside 32-bit words.

## Dependencies
No direct includes. It depends only on standard C integer semantics and on callers respecting the documented word-size assumptions.

## Integration Points
The header underpins the floating-point representation helpers in the math-emulation subsystem. Macros from headers like `sgl_float.h` and the unseen shared format headers ultimately rely on these primitives to interpret sign, exponent, mantissa, and status-register subfields.

## Risks
The interface assumes 32-bit layout and a specific bit-ordering convention. Any mismatch with compiler integer behavior or caller expectations would corrupt field extraction globally. Because the API is macro-based, arguments with side effects would be unsafe.

## Test/Build Signals
Build signal: widespread compile success across the math-emulation headers that expand these macros.
Behavioral signals: correct sign/exponent/mantissa decoding in higher-level arithmetic paths and absence of architecture-specific bitfield regressions.
