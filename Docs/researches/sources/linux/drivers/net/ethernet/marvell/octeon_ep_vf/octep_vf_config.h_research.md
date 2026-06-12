# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_config.h

## Purpose
This header defines VF driver configuration limits, defaults, accessor macros, and configuration structures for input queues, output queues, MSI-X, and active ring counts.

## Important APIs/Data Structures
Important constants include descriptor limits, doorbell minimum, RX buffer size, refill threshold, interrupt coalescing defaults, MSI-X name size, wake threshold, and MTU bounds. Structures are `struct octep_vf_iq_config`, `struct octep_vf_oq_config`, `struct octep_vf_ring_config`, `struct octep_vf_msix_config`, and `struct octep_vf_config`. `CFG_GET_*` macros provide uniform access to fields.

## Control Flow
The header has no runtime flow. Chip-specific setup initializes `struct octep_vf_config`; queue setup and main lifecycle code read it through `CFG_GET_*` macros to allocate rings, configure thresholds, set real queue counts, and report channel counts.

## Dependencies
It depends on Linux Ethernet constants, `PAGE_SIZE`, and `SKB_WITH_OVERHEAD()` through including files. It is included by all major VF C files.

## Integration Points
TX/RX queue code uses descriptor counts, buffer sizes, and refill thresholds. Chip setup uses the ring and MSI-X fields to describe hardware capabilities. Ethtool channel reporting uses max and active IO ring accessors. Main probe uses MTU defaults and bounds.

## Risks
Hard-coded descriptor counts and power-of-two assumptions must remain aligned with ring index math. RX buffer size and maximum MTU must match hardware and PF firmware capabilities. Accessor macros are lvalues for some fields, so careless use can mutate config unexpectedly.

## Test/Build Signals
Compile-time signal is successful inclusion across VF sources. Runtime validation comes from correct queue allocation sizes, channel reporting, MTU enforcement, RX refill behavior, and queue wake behavior under TX pressure.
