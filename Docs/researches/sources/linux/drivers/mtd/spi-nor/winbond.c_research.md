# Research: sources/linux/drivers/mtd/spi-nor/winbond.c

## Purpose
This file registers Winbond SPI NOR parts and applies Winbond-specific fixups for SFDP quirks, multi-die readiness, Extended Address Register cleanup, and OTP operation wiring.

## Important APIs/data structures
The exported manufacturer object is `spi_nor_winbond`. `winbond_nor_parts` enumerates W25X/W25Q/W25M/W25H families with IDs, sizes, lock flags, OTP layouts, and fixups. Fixup objects include `w25q128_fixups`, `w25q256_fixups`, `winbond_nor_multi_die_fixups`, and global `winbond_nor_fixups`. `winbond_nor_otp_ops` maps OTP reads/writes/erase/lock to SPI NOR security-register helpers.

## Control flow
Post-BFPT fixups correct known SFDP problems: a Zetta clone reporting 2 MiB instead of 16 MiB, and W25Q256 variants distinguished by JESD216A minor version. Multi-die fixups infer die count from size and install `winbond_nor_multi_die_ready()`, which selects each die and checks SR readiness. Late init installs OTP ops when an OTP organization exists and overrides 4-byte address-mode handling so EX4B also clears EAR.

## Dependencies
The file depends on SPI NOR core helpers, `spi_mem_exec_op()`, controller register writes, generic EN4B/EX4B handling, and OTP helper functions. It uses SPI memory operations for WREAR and SELDIE opcodes.

## Integration points
The parts table participates in SPI NOR manufacturer matching. Fixups mutate parsed parameters before the generic core creates MTD capabilities. The custom ready function integrates with wait loops on multi-die devices, and the custom 4-byte mode function protects 3-byte reads after leaving 4-byte mode.

## Risks
Die count is inferred rather than read from SFDP tables, so unusual part sizes would break readiness checks. Clearing EAR after EX4B requires write-enable/write-disable sequencing; failure can make 3-byte reads access the wrong 16 MiB window. JEDEC ID reuse means behavior depends on BFPT version, which may not distinguish every clone.

## Test/build signals
Build success requires SPI NOR core and OTP helpers. Runtime signals include correct capacity for W25Q128 clones, `SNOR_F_4B_OPCODES` on compatible W25Q256JV, successful per-die status checks, and normal reads after leaving 4-byte mode.
