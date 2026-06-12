# Research: sources/linux/drivers/nvmem/rockchip-efuse.c

## Purpose
Provides read-only eFuse NVMEM support for several Rockchip SoCs using generation-specific MMIO read sequences.

## Important APIs/data structures
`struct rockchip_efuse_chip` stores device, base, and clock. Three read callbacks implement RK3288-style byte strobes, RK3328 secure-offset auto-read, and RK3399 word reads.

## Control flow
Probe obtains SoC-specific read callback from match data, maps MMIO, gets `pclk_efuse`, chooses size from `rockchip,efuse-size` or resource size, and registers. Reads enable the clock, execute the proper hardware sequence, copy requested bytes, put hardware in standby, and disable the clock.

## Dependencies
Uses clock framework, MMIO, delays, OF match data/properties, and NVMEM provider core.

## Integration points
Supports deprecated generic and RK3066/RK3188/RK3228/RK3288/RK3368/RK3328/RK3399 compatibles with legacy fixed cells.

## Risks
The static NVMEM config is mutated per probe, so multiple instances could share state. RK3328 adds a secure-size offset and returns `-EIO` if finish status is missing. Partial reads allocate temporary aligned buffers.

## Test/build signals
Probe errors include missing match data, missing clock, and NVMEM registration failure. Read failures include clock enable errors and RK3328 finish status failures.
