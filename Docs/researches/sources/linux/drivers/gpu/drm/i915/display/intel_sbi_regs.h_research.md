# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sbi_regs.h

## Purpose

`intel_sbi_regs.h` defines MMIO registers, command/status fields, response bits, and known sideband offsets for Intel display SBI access.

## Important APIs/data structures

- Indirect access registers: `SBI_ADDR`, `SBI_DATA`, and `SBI_CTL_STAT`.
- Address/control helpers include `SBI_ADDR_VALUE()`, `SBI_CTL_DEST_ICLK`, `SBI_CTL_DEST_MPHY`, operation encodings for IO/CR reads and writes, `SBI_CTL_OP_WR`, response masks, and busy/ready status values.
- Sideband offsets include SSC divider/phase, dither phase, SSC control, AUX divider, data buffer, and general configuration registers.
- Bit helpers define SSC divider selection, increment, direction, propagation, path selection, disable, AUX divider selection, and buffer-enable disablement.

## Control flow

The file has no control flow. `intel_sbi.c` uses these constants to program indirect SBI transactions, and other display code can use the offsets/bitfields as transaction targets through the SBI helper API.

## Dependencies

- Includes `intel_display_reg_defs.h` for `_MMIO`, `REG_GENMASK`, `REG_FIELD_PREP`, and `REG_BIT`.

## Integration points

- `intel_sbi_rw()` uses address/data/control/status definitions for all sideband transactions.
- Clock spread-spectrum and MPHY setup code can use the sideband offsets and bitfields through `intel_sbi_read()`/`intel_sbi_write()`.

## Risks

- Incorrect operation or destination encodings can make sideband transactions fail or hit the wrong target.
- Some masks use plain shifts instead of newer register-field helpers; callers must avoid mixing raw and prepared values incorrectly.
- Register offsets are platform-specific to the SBI block described by this file.

## Test/build signals

- Build coverage should catch macro syntax and include-order issues.
- Runtime signals include successful SBI ready/completion waits and no `SBI_RESPONSE_FAIL` errors when programming SSC/MPHY paths.
