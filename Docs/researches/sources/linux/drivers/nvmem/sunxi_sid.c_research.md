# Research: sources/linux/drivers/nvmem/sunxi_sid.c

## Purpose
Registers Allwinner sunxi Security ID/efuse memory as read-only OTP NVMEM and adds its contents to kernel randomness.

## Important APIs/data structures
`struct sunxi_sid_cfg` defines value offset, size, and whether register-readout is needed. `sunxi_sid_read()` copies direct MMIO words; `sun8i_sid_read_by_reg()` uses the PRCTL/RDKEY command path for unreliable H3 direct reads.

## Control flow
Probe matches SoC config, maps MMIO, allocates NVMEM config, chooses direct or register-based read callback, registers, then reads the whole region into a temporary buffer and calls `add_device_randomness()`. Reads handle full words and trailing bytes.

## Dependencies
Uses MMIO, iopoll, OF match data, NVMEM core, allocation, and the random subsystem.

## Integration points
Supports multiple Allwinner compatibles from A10 through H6/D1 variants, with legacy fixed cells enabled.

## Risks
The entropy seeding read ignores the callback return value, so failed register readout may still feed zero/partial data. H3 requires command readout due to unreliable direct offset. Stride is 4 while word size is 1, affecting valid accesses.

## Test/build signals
Timeout from `sun8i_sid_register_readout()` indicates hardware command failure. Successful probe exposes `sunxi-sid` and seeds randomness from configured size.
