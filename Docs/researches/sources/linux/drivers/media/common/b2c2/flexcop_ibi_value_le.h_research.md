# Research: sources/linux/drivers/media/common/b2c2/flexcop_ibi_value_le.h

## Purpose
This generated header defines the little-endian layout of `flexcop_ibi_value`, the register-access union used by the FlexCop common driver.

## Important APIs/Data Structures
- `typedef union flexcop_ibi_value` exposing `raw` and named bitfield structs.
- Little-endian layouts for hardware blocks including DMA, two-wire/I2C, LNB, miscellaneous control, IRQ, reset, PID filtering, MAC address, CI/PI/DVB, SRAM, and WAN.
- Register-specific field names such as `tw_sm_c_100.st_done`, `ctrl_208.Rcv_Data_sig`, and `sram_dest_reg_714.NET_Dest`.

## Control Flow
The file has no runtime logic. It is selected by `flexcop-reg.h` when `__LITTLE_ENDIAN` is defined, giving the C implementation a register-specific symbolic view over 32-bit IBI values.

## Dependencies
- Requires `u32` and inclusion from the FlexCop header stack.
- Must stay field-name compatible with the big-endian generated header.
- Used with hardware access callbacks in `struct flexcop_device`.

## Integration Points
All read-modify-write register operations in the listed FlexCop files use this union on little-endian builds. It allows source files to name semantic fields without manually shifting and masking `raw` values.

## Risks
- Manual edits are unsafe because the header is generated and encodes hardware bit positions.
- Bitfield layout errors can silently program wrong hardware bits.
- The common code assumes both endian headers expose identical struct and member names.

## Test/Build Signals
- Build signal: ordinary little-endian kernel builds should include this file through `flexcop-reg.h`.
- Runtime signal: chip revision detection, I2C transfers, PID filtering, MAC filtering, and SRAM routing all indirectly validate these bitfield mappings.
- Debug signal: `deb_*` logs that print raw IBI values can help correlate expected bitfield writes with hardware state.
