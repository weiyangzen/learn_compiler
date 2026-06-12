# Research: sources/linux/drivers/media/common/b2c2/flexcop-reg.h

## Purpose
This header is the register and enum contract for the B2C2 FlexCop common driver. It selects the endian-specific bitfield union and names the chip revisions, device types, bus types, I2C ports, SRAM routing options, DMA indices, and IBI register offsets.

## Important APIs/Data Structures
- `flexcop_revision_t`, `flexcop_device_type_t`, and `flexcop_bus_t` identify hardware variants.
- `flexcop_i2c_port_t` and `flexcop_access_op_t` describe internal I2C transactions.
- `flexcop_sram_dest_t`, `flexcop_sram_dest_target_t`, `flexcop_sram_type_t`, and `flexcop_wan_speed_t` describe SRAM routing/control fields.
- `flexcop_ibi_register` enumerates register offsets from DMA blocks through SRAM/WAN registers.
- `flexcop_set_ibi_value(reg, attr, val)` is a convenience macro for read-modify-write bitfield updates.

## Control Flow
This header has no runtime control flow. At compile time it includes `flexcop_ibi_value_le.h` or `flexcop_ibi_value_be.h` depending on kernel endian macros, then exposes constants and macros used by C files to address FlexCop registers.

## Dependencies
- Requires exactly one of `__LITTLE_ENDIAN` or `__BIG_ENDIAN`.
- Depends on `u32` and related kernel integer types being visible through including headers.
- Declares external `ibi_zero`, defined by `flexcop.c`.

## Integration Points
All FlexCop common files use this header indirectly through `flexcop.h` and `flexcop-common.h`. Bus-specific PCI/USB code also depends on the register enum and IBI union to implement `read_ibi_reg` and `write_ibi_reg`.

## Risks
- The bitfield union is endian-sensitive; selecting the wrong generated header corrupts register programming.
- `flexcop_set_ibi_value` assumes a local variable named `fc`, making it concise but context-dependent.
- Register offsets and enum values are hardware ABI and should not be renumbered.

## Test/Build Signals
- Build signal: missing endian macros trigger a hard preprocessor error.
- Integration signal: any bitfield-name mismatch appears as compile failures in FlexCop C files.
- Runtime signal: sane revision, I2C, PID, and SRAM behavior depends on correct offset and bitfield mapping.
