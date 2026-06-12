# Research: sources/linux/arch/arm/boot/compressed/head-xscale.S

## Purpose
This startup fragment sanitizes the startup state for XScale CPUs by flushing caches and disabling MMU/data cache/instruction cache before the common decompressor path executes.

## Important APIs/data structures
- `__XScale_start` is the entry label merged into decompressor startup.

## Control flow
- The code scans through currently executing memory to ensure it touches the same cache footprint, drains writeback, flushes instruction and data caches, reads CP15 control state, clears the MMU and cache-enable bits, and writes the control register back.

## Dependencies
- Uses ARM CP15 operations and is only included when `CONFIG_CPU_XSCALE` is enabled in the compressed Makefile.

## Integration points
- Runs as part of the architecture-specific decompressor startup path, preparing a predictable execution environment for subsequent C code.

## Risks
- Like other early startup fragments, this code assumes precise CPU behavior; incorrect changes would break boot before any ordinary diagnostics are available.

## Test/build signals
- Runtime success is the decompressor starting reliably on XScale hardware even when caches or MMU were active at handoff.
