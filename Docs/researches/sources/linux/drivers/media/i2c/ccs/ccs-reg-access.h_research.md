# Research: sources/linux/drivers/media/i2c/ccs/ccs-reg-access.h

## Purpose

`ccs-reg-access.h` declares the CCS register-access API and convenience macros for named register reads and writes. It hides raw CCI register details from most driver logic while preserving access to address-based helpers when quirks or SMIA legacy registers need them.

## Important APIs/Data Structures

- `CCS_REG_ADDR(reg)` extracts the 16-bit address portion from a register macro.
- Public functions include `ccs_read_addr()`, `ccs_read_addr_8only()`, `ccs_read_addr_noconv()`, `ccs_write_addr()`, `ccs_write_data_regs()`, and `ccs_reg_conv()`.
- `ccs_read(sensor, reg_name, val)` expands to `ccs_read_addr(sensor, CCS_R_##reg_name, val)`.
- `ccs_write(sensor, reg_name, val)` expands to `ccs_write_addr(sensor, CCS_R_##reg_name, val)`.
- Forward-declares `struct ccs_sensor` and includes `ccs-regs.h` for register macros.

## Control Flow

This header has no executable flow. Its macros determine the call shape used throughout `ccs-core.c`: named logical register access is converted at compile time to address-based helper calls implemented in `ccs-reg-access.c`.

## Dependencies

- Includes Linux I2C and integer types.
- Includes `ccs-regs.h`, which defines all `CCS_R_*` register constants.
- Implementation depends on `ccs.h`, quirk callbacks, parsed static data, and `sensor->regmap`.

## Integration Points

- Used by `ccs.h`, making register access helpers available to core and quirk code.
- `ccs-core.c` uses the named macros for standard CCS registers and direct address helpers for legacy SMIA or private registers.
- `ccs-quirk.c` uses `ccs_write_addr()` for fixed register tables.
- `ccs-reg-access.c` implements all declarations.

## Risks

- The include guard name `SMIAPP_REGS_H` is historical and does not match the file name, which can confuse maintainers.
- Macro-based register names require exact `CCS_R_*` definitions; typos become compile failures rather than runtime errors.
- Direct address helpers can bypass semantic clarity and should be reserved for legacy/private registers or parser-provided data.

## Test/Build Signals

- Build signal is that every `ccs_read()` and `ccs_write()` macro expansion resolves to a valid `CCS_R_*` register.
- Runtime signal is successful register I/O through the implementation, including conversion and quirk behavior.
