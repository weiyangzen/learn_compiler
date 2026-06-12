# Research: sources/linux/arch/arm/mach-rpc/io-acorn.S

## Purpose
Provides stub implementations of `insl` and `outsl` for Acorn machines where those PC-style string I/O operations do not make architectural sense.

## Important APIs/Data Structures
- `insl` and `outsl` are both exported entry points.
- The local string `.Liosl_warning` is passed to `_printk` with the caller address.

## Control Flow
Both entry points branch to the same warning path, which prints a kernel warning indicating that `insl/outsl` were called and from where.

## Dependencies
Depends on ARM linkage helpers and `_printk`.

## Integration Points
Acts as a compatibility fallback for code that links against these symbols even though the platform does not support meaningful implementations.

## Risks
The file intentionally does not perform the requested I/O. Any runtime caller is already suspect and will only get a warning, not functional behavior.

## Test/Build Signals
Build-time linkage is the main signal; runtime use should be rare and show up as warning messages.
