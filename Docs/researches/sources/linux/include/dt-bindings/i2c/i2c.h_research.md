# Research: sources/linux/include/dt-bindings/i2c/i2c.h

## Purpose
This header defines flag bits that device-tree I2C child nodes can OR into an address cell to request 10-bit addressing or mark a target as own-slave addressable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_I2C_I2C_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 2 object-like constants and 0 function-like helper macros.
- Dominant macro families: `I2C` (2).
- Representative macros: `I2C_TEN_BIT_ADDRESS = (1 << 31)`, `I2C_OWN_SLAVE_ADDRESS = (1 << 30)`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
I2C child node `reg` values can combine an address with these high-bit flags. The OF I2C population path masks and interprets these bits before registering an I2C client or slave endpoint.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. The flag bits live in the high address bits; collisions with address masking or missing flag stripping can produce invalid device addresses.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For I2C flags, verify a DTS using 7-bit, 10-bit, and own-slave forms compiles and is parsed into the expected client address flags. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
