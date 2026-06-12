# Research: sources/linux/drivers/nvmem/rmem.c

## Purpose
Registers reserved memory regions as read-only NVMEM providers, with optional Mobileye EyeQ5 bootloader-config checksum validation.

## Important APIs/data structures
`struct rmem` stores device, NVMEM handle, and `struct reserved_mem`. Match data may provide a checksum callback. `rmem_read()` memremaps the reserved region only for each read.

## Control flow
Probe looks up reserved memory from the node, builds a read-only NVMEM config sized to the reserved region, optionally validates the EyeQ5 header and CRC, then registers. Reads bounds-check, map the physical memory, copy bytes, and unmap.

## Dependencies
Uses OF reserved memory lookup, memremap/memunmap, CRC32, heap allocation, and NVMEM core.

## Integration points
Matches generic `nvmem-rmem` and `mobileye,eyeq5-bootloader-config`; the latter expects a magic/version/size header and trailing CRC.

## Risks
Repeated memremap is intentionally slower but reduces accidental writes. Invalid EyeQ5 header size is rejected before large allocation. Checksum failure prevents provider registration.

## Test/build signals
Runtime diagnostics include reserved memory lookup failure, remap failure, and detailed checksum mismatch output.
