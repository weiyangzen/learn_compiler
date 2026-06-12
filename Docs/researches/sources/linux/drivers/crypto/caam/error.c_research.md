# Research: sources/linux/drivers/crypto/caam/error.c

## Purpose
This file translates raw CAAM/JR/QI status codes into kernel error logs and negative errno values. It also exports a few global runtime properties used elsewhere in the CAAM driver stack.

## Important APIs/Data Structures
- `caam_strstatus()`: top-level status-decoding entrypoint.
- Source-specific reporters: `report_ccb_status()`, `report_jump_status()`, `report_deco_status()`, `report_qi_status()`, `report_jr_status()`, `report_cond_code_status()`.
- `caam_dump_sg()`: debug-only scatterlist hex dump helper.
- Exported globals: `caam_little_end`, `caam_imx`, `caam_ptr_sz`.
- Static lookup tables for descriptor, QI, CHA, generic error, and RNG-specific error text.

## Control Flow
Callers pass a hardware status word to `caam_strstatus()`, which extracts the status source field and dispatches to a reporter from a small table. Reporters parse subfields like CHA ID, descriptor index, or QI error ID, pick human-readable strings when available, log with `dev_err*`, and return an errno. The CCB path special-cases ICV-check failures as `-EBADMSG` rather than a generic failure. In debug builds, `caam_dump_sg()` iterates scatterlists, maps pages temporarily, and prints their contents.

## Dependencies
- CAAM status/command fields from `regs.h` and `desc.h`.
- Generic kernel logging and optional highmem mapping APIs.

## Integration Points
- Used directly by JR, RNG, PRNG, key generation, and QI code via `caam_jr_strstatus()` / `caam_qi2_strstatus()` wrappers from `error.h`.
- Exposes runtime hardware properties consumed by descriptor builders and platform logic.

## Risks
- Several status-source handlers are placeholders that only log “not implemented”, so some hardware failures remain under-decoded.
- Error reporting is ratelimited in places, which is helpful operationally but can hide repeated fault detail during debugging.

## Test/Build Signals
- Built as a standalone module source and exports symbols used broadly.
- Runtime signal is primarily logged error text quality and correct errno mapping in upper layers.
