# Research: sources/linux/drivers/media/common/b2c2/flexcop_ibi_value_be.h

## Purpose
This generated header defines the big-endian layout of `flexcop_ibi_value`, the union used to access FlexCop IBI registers as raw 32-bit values or named bitfields.

## Important APIs/Data Structures
- `typedef union flexcop_ibi_value` with `u32 raw` plus one struct per register layout.
- Big-endian bitfield orderings for DMA, I2C, reset, IRQ, PID filters, MAC address, CI/PI/DVB, SRAM, and WAN control registers.
- The include guard `__FLEXCOP_IBI_VALUE_INCLUDED__` prevents duplicate union definitions.

## Control Flow
There is no runtime control flow. `flexcop-reg.h` includes this file only when `__BIG_ENDIAN` is defined, allowing C code to use the same field names while the compiler emits the correct bit layout for big-endian hosts.

## Dependencies
- Requires kernel integer type `u32`.
- Selected by preprocessor logic in `flexcop-reg.h`.
- Field names are consumed throughout the FlexCop common driver by read-modify-write operations.

## Integration Points
The union is the central type returned by `read_ibi_reg()` and passed to `write_ibi_reg()`. Files such as `flexcop-i2c.c`, `flexcop-hw-filter.c`, `flexcop-sram.c`, and `flexcop.c` depend on these exact field names to program hardware registers.

## Risks
- The file is generated and explicitly says not to edit it; manual changes can desynchronize endian layouts.
- C bitfield layout is compiler-sensitive, so correctness depends on the kernel/toolchain assumptions used to generate and consume the header.
- Any mismatch with little-endian names would break common source portability across endian targets.

## Test/Build Signals
- Build signal: big-endian configurations must compile the same FlexCop C code using this union.
- Runtime signal: successful I2C, reset, PID, MAC, and SRAM programming on big-endian systems indicates field order correctness.
- Regression signal: wrong bit order would usually appear as hardware non-response rather than a clean compile error.
