# Research: sources/linux/drivers/staging/octeon/ethernet-defines.h

## Purpose
Centralizes compile-time policy and hardware counter constants for the Octeon Ethernet driver.

## Important APIs/Data Structures
Defines `REUSE_SKBUFFS_WITHOUT_FREE`, `USE_ASYNC_IOBDMA`, `MAX_OUT_QUEUE_DEPTH`, FAU counter locations, and `TOTAL_NUMBER_OF_PORTS`.

## Control Flow
There is no runtime flow. Preprocessor choices alter RX/TX behavior: skb reuse is disabled under netfilter, and async IOBDMA is enabled when CVMSEG is configured.

## Dependencies
Depends on Octeon CVMX constants such as `CONFIG_CAVIUM_OCTEON_CVMSEG_SIZE`, `CVMX_FAU_REG_END`, and `CVMX_PIP_NUM_INPUT_PORTS`.

## Integration Points
Included by core, RX, TX, and memory files to agree on queue depths, FAU accounting, and port array sizing.

## Risks
`REUSE_SKBUFFS_WITHOUT_FREE` affects memory ownership in the TX/RX path and can cause hard-to-debug networking issues if skb cleanup assumptions are wrong. FAU offsets must not collide with other hardware users.

## Test/Build Signals
Compile should resolve all CVMX constants on Octeon and via stubs under compile-test. Runtime stress should validate TX queue cleanup and packet-buffer refill counters.
