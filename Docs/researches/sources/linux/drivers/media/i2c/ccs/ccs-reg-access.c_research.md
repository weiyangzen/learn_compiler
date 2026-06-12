# Research: sources/linux/drivers/media/i2c/ccs/ccs-reg-access.c

## Purpose

`ccs-reg-access.c` centralizes CCS register reads, writes, unit conversion, static-data read-only register overrides, quirk-based register redirection/suppression, and bulk manufacturer-specific register writes. It is the low-level access layer used by the core driver and quirks.

## Important APIs/Data Structures

- Public APIs: `ccs_read_addr()`, `ccs_read_addr_8only()`, `ccs_read_addr_noconv()`, `ccs_write_addr()`, `ccs_write_data_regs()`, and `ccs_reg_conv()`.
- Conversion helpers translate CCS floating-point or ireal clock values into integer Hz-like values multiplied by one million.
- `__ccs_static_data_read_ro_reg()` searches parsed `struct ccs_reg` arrays for read-only static-data values.
- `ccs_read_addr_raw()` coordinates static-data lookup, register-access quirks, forced 8-bit reads, conversion, and actual CCI reads.
- `MAX_WRITE_LEN` limits bulk-write chunks to 32 bytes.

## Control Flow

- Reads first try parsed static-data read-only registers when enabled.
- If quirk access is enabled, `reg_access` may rewrite the register/value, suppress hardware access with `-ENOIOCTLCMD`, or fail the operation.
- Actual register reads go through `cci_read()` and optional `ccs_reg_conv()`.
- Writes run the quirk `reg_access` callback first, then use `cci_write()` unless the quirk suppresses the access.
- Bulk register writes iterate parsed manufacturer-specific register arrays, split long values into chunks, log hex debug data, retry failed `regmap_bulk_write()` calls up to ten times, and abort on persistent failure.

## Dependencies

- Includes Linux unaligned access, delay, hex formatting, and I2C APIs.
- Includes `ccs.h` for sensor state, static-data containers, quirk macros, and register definitions.
- Includes `ccs-limits.h` because clock value conversion depends on `CLOCK_CAPA_TYPE_CAPABILITY`.
- Uses CCI/regmap helpers from the broader media stack through `sensor->regmap`.

## Integration Points

- `ccs-core.c` uses `ccs_read()`/`ccs_write()` macros from `ccs-reg-access.h` for almost every sensor register interaction.
- `ccs_read_all_limits()` uses `ccs_read_addr_noconv()` so raw limit values can be stored before later conversion.
- `ccs_write_msr_regs()` uses `ccs_write_data_regs()` for parsed static-data manufacturer registers.
- Quirk code uses `ccs_write_addr()` for private register sequences.
- Static-data register arrays populated by `ccs-data.c` can override hardware reads for read-only registers.

## Risks

- `__ccs_read_addr()` accepts an `only8` parameter but does not currently use it directly; forced 8-bit behavior depends on CCI/register metadata or may be incomplete.
- Static-data register lookup assumes register arrays are ordered and non-overlapping enough for its early-break logic.
- Clock conversion rejects negative floats and special NaNs but saturates infinity and large values to `~0`, which downstream code must tolerate.
- Bulk writes retry with sleeps but do not perform readback verification.
- Quirk `reg_access` can suppress hardware access and return success with a default zero read value, so quirk logic must be precise.

## Test/Build Signals

- Build signal is successful linking with CCI, regmap, quirk, and static-data structures.
- Runtime signals include successful limit reads, static-data read-only overrides, manufacturer register writes, and no conversion overflow warnings except for malformed hardware values.
- Focused tests should cover float/ireal conversion, static-data register range lookup for 8/16/32-bit reads, quirk suppression semantics, and retry failure reporting in `ccs_write_data_regs()`.
