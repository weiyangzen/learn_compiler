# Research: sources/linux/drivers/reset/reset-zynq.c

## Purpose
Provides a Xilinx Zynq reset controller backed by the SLCR syscon register map.

## Important APIs/Data Structures
`struct zynq_reset_data` stores the SLCR regmap, reset controller, and base offset from the platform memory resource.

## Control Flow
Probe allocates private data, looks up the `syscon` phandle, reads the memory resource start as the reset register offset, computes reset count from resource size, and registers the controller. Assert/deassert compute bank and bit from the reset ID and update the corresponding SLCR register. Status reads the same register and returns the bit state.

## Dependencies
Depends on syscon regmap lookup, platform resources, reset-controller core, OF matching, and built-in platform driver registration.

## Integration Points
Compatible string is `xlnx,zynq-reset`. The reset register range is described by the platform resource while the actual MMIO access goes through the SLCR syscon.

## Risks
The code uses `BITS_PER_LONG` for bank width while registers are spaced by 4 bytes; on 64-bit builds that would imply 64 reset IDs per 32-bit register. Deassert passes `~BIT(offset)` as the value to `regmap_update_bits()`, relying on the mask to clear the bit.

## Test/Build Signals
Build should catch syscon and reset-controller dependencies. Runtime checks should verify correct bank calculation, SLCR phandle lookup, and status polarity for representative reset IDs.
