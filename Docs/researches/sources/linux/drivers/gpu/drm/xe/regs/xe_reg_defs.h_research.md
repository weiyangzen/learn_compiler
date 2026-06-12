# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_reg_defs.h

## Purpose
This header defines the typed register representation used across Xe register headers and access layers.

## Important APIs/Data Structures
`struct xe_reg` packs register address and option bits into a 32-bit raw value with fields for `addr`, `masked`, `mcr`, and `vf`. `struct xe_reg_mcr` wraps `struct xe_reg` for multicast/replicated registers. Macros include `XE_REG_ADDR_MAX`, `XE_REG_OPTION_MASKED`, `XE_REG_OPTION_VF`, `XE_REG_INITIALIZER`, `XE_REG`, `XE_REG_MCR`, and helper `xe_reg_is_valid()`.

## Control Flow
The only function-like control is the inline validity check returning whether the address field is nonzero. Macro expansion creates typed compile-time register constants and marks option bits.

## Dependencies
It includes Intel pick and register-bit helper headers plus Linux build, log2, and size helpers. The bitfield width uses `const_ilog2(XE_REG_ADDR_MAX)`, and the file statically asserts that `struct xe_reg` remains one `u32`.

## Integration Points
Every Xe register header depends on these types and macros. MMIO, MCR, register save/restore, RTP, and KUnit register tests all use the raw/typed representation.

## Risks
The 4 MiB address limit is encoded into the bitfield width; registers outside that range cannot be represented without changing the type contract. Misusing `struct xe_reg` for MCR registers bypasses the intended type separation.

## Test/Build Signals
Build failures would catch size changes or missing helper definitions. `xe_rtp_test.c` exercises raw register fields, masked options, and MCR tagging behavior indirectly.
