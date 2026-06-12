# Research: sources/linux/arch/s390/include/asm/numa.h

## Purpose
Exposes the single s390 NUMA setup hook while compiling down to a no-op on non-NUMA builds.

## Important APIs/data structures
The API is `numa_setup()`, either declared for `CONFIG_NUMA` or provided as an empty inline stub.

## Control flow
Boot code calls `numa_setup()`. On NUMA-enabled kernels the real implementation runs; otherwise the call compiles away.

## Dependencies
Depends on `linux/numa.h` only when NUMA is enabled.

## Integration points
Used during early memory/topology initialization.

## Risks
The main risk is callers assuming NUMA setup always does real work; on non-NUMA builds it is explicitly inert.

## Test/build signals
Signals come from both NUMA and non-NUMA build coverage and successful early boot memory setup in each case.
