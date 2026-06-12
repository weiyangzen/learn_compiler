# Research: sources/linux/include/linux/timeriomem-rng.h

## Purpose
Defines platform data for an MMIO timer-based random number generator driver.

## Important APIs/Data Structures
`struct timeriomem_rng_data` stores the MMIO address, read period in microseconds, and entropy quality measured as bits of entropy per 1024 bits read.

## Control Flow
Platform code supplies this data to the RNG driver. The driver samples the MMIO address at the configured period and reports entropy quality to the random subsystem.

## Dependencies
The header uses `void __iomem *` for MMIO address annotation.

## Integration Points
Platform device setup and the timeriomem RNG driver share this contract; the random subsystem consumes quality information.

## Risks
Wrong period or quality values can overstate entropy or waste CPU. The MMIO address must remain mapped and valid for the device lifetime.

## Test/Build Signals
Build the timeriomem RNG driver. Platform tests should verify MMIO reads, sampling cadence, and entropy quality registration.
