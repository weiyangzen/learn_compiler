# Research: sources/linux/drivers/nvmem/vf610-ocotp.c

## Purpose
Provides Vybrid VF610 OCOTP fuse reads through the OCOTP controller timing and address mapping rules.

## Important APIs/data structures
`base_to_fuse_addr_mappings` maps sparse base offsets to fuse addresses. `struct vf610_ocotp` stores base, clock, device, NVMEM handle, and calculated timing. Helpers wait for busy clear and compute timing fields from clock rate.

## Control flow
Probe maps MMIO, gets clock, calculates timing, sets resource size, and registers 4-byte stride NVMEM. Reads map each requested offset to a fuse address; mapped entries program timing/address/read-control, wait for completion, clear errors if present, and return read data, while unmapped offsets return zero.

## Dependencies
Uses clock framework, MMIO, delays, bit masks, platform resources, OF matching, and NVMEM provider core.

## Integration points
Matches `fsl,vf610-ocotp`; NVMEM consumers see the full resource-sized sparse view with zeroes for unmapped offsets.

## Risks
`vf610_get_fuse_address()` returns zero for a valid first mapping but the read path checks `fuse_addr > 0`, so offset `0x400` maps to zero output rather than reading fuse address zero. Timing math depends on clock rate and TRM assumptions.

## Test/build signals
Runtime debug logs note OCOTP error reads; timeout returns `-ETIMEDOUT`. Probe logs clock acquisition failures.
