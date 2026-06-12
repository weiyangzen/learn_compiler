# Research: sources/linux/drivers/gpu/drm/arm/display/include/malidp_io.h

## Purpose
This header provides small register I/O helpers for Mali display and Komeda hardware blocks. It centralizes 32-bit offset addressing, masked writes, 64-bit register pairs, and grouped writes.

## Important APIs/data structures
APIs are `malidp_read32()`, `malidp_write32()`, `malidp_write64()`, `malidp_write32_mask()`, and `malidp_write_group()`. The helpers accept a `u32 __iomem *base` and byte offsets, converting offsets to 32-bit word positions.

## Control flow
Callers read or write hardware registers through these wrappers. `malidp_write32_mask()` performs read-modify-write, while `malidp_write_group()` writes sequential 32-bit values.

## Dependencies
It depends on `<linux/io.h>` for `readl()` and `writel()` plus kernel bit helpers such as `lower_32_bits()` and `upper_32_bits()`.

## Integration points
D71 device and component programming use these helpers heavily for GCU, LPU, CU, DOU, layer, scaler, and timing registers.

## Risks
Offsets are byte offsets, not array indices; wrong units would address the wrong register. `malidp_write64()` assumes low word then high word order. Masked writes are not lock-protected and should only be used where surrounding atomic/driver sequencing is sufficient.

## Test/build signals
Compile coverage is immediate because inline users must type-check. Runtime signals include correct register programming, stable interrupt clearing, and readable debugfs register dumps.
