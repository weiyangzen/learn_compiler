# Research: sources/linux/drivers/crypto/caam/error.h

## Purpose
This header exposes CAAM status-reporting helpers, a scatterlist dump utility, and a small algorithm classification helper used by multiple CAAM modules.

## Important APIs/Data Structures
- `CAAM_ERROR_STR_MAX`: maximum string size constant.
- `caam_strstatus()`: generic decoder interface.
- Convenience macros: `caam_jr_strstatus()` and `caam_qi2_strstatus()`.
- `caam_dump_sg()`: debug dump helper.
- `is_mdha(u32 algtype)`: inline check for MDHA-selected algorithm types.

## Control Flow
No standalone runtime flow exists here. Callers include the header to invoke the status translator or inspect algorithm type.

## Dependencies
- Includes `desc.h` for algorithm selector bits used by `is_mdha()`.

## Integration Points
- Used by JR-based request paths, QI paths, and key-generation code for consistent error handling.

## Risks
- The `caam_qi2_strstatus()` naming reflects one QI-specific translation mode; users must choose the correct wrapper for the status encoding they receive.

## Test/Build Signals
- Compile-time only; behavior is realized in `error.c`.
