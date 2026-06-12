# Research: sources/linux/tools/include/linux/io.h

## Purpose
Public Linux tools wrapper for architecture I/O accessors.

## Important APIs/data structures
Re-exports APIs from `asm/io.h`.

## Control flow
Only include guard and include dispatch.

## Dependencies
Includes `asm/io.h`.

## Integration points
Preferred include path for tools code needing `readl`, `writel`, and related MMIO helpers.

## Risks
All behavior depends on the selected architecture or generic `asm/io.h` provider.

## Test/build signals
Compile representative MMIO users.
