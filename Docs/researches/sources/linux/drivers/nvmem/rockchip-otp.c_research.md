# Research: sources/linux/drivers/nvmem/rockchip-otp.c

## Purpose
Implements Rockchip OTP NVMEM for PX30/RK3308/RK3528/RK356x/RK3576/RK3588 families with SoC-specific clocks, offsets, word sizes, and read engines.

## Important APIs/data structures
`struct rockchip_data` carries size, read offset, word size, clock names, and low-level read callback. `struct rockchip_otp` stores base, bulk clocks, reset array, and match data. Helpers reset the PHY, poll/clear status, and toggle ECC.

## Control flow
Probe matches data, maps MMIO, allocates bulk clock descriptors, gets clocks and resets, fills NVMEM config, and registers. The generic read enables all clocks, applies read offset, aligns multi-byte word reads into a temporary buffer, dispatches to SoC callback, copies requested bytes, then disables clocks.

## Dependencies
Uses clock bulk APIs, reset controller arrays, MMIO/iopoll, OF match data, delays, and NVMEM provider core.

## Integration points
Matches multiple Rockchip OTP compatibles and supports legacy fixed cells. Low-level callbacks cover user FSM, ECC-enabled 16-bit data, and RK3588 auto-read paths.

## Risks
ECC errors on RK3568-class parts return `-EIO`. Multi-word alignment must match each SoC `word_size`. Reset and clock sequencing are required for reliable reads.

## Test/build signals
Logs include reset failures, ECC enable timeout, read setup timeout, ECC check errors, clock get/enable errors, and NVMEM registration failure.
