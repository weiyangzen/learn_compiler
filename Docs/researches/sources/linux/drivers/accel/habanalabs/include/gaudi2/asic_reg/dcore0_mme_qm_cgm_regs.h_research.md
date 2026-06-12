# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_cgm_regs.h

## Purpose
This header provides the compact congestion-management register map for the MME queue manager. It is a small sidecar block dedicated to CGM configuration and status.

## Important APIs/Data Structures
Its API surface is only three address macros at 0x40CAD80 through 0x40CAD88: `CFG`, `STS`, and `CFG1`. Even with minimal naming detail, that trio strongly suggests a configure-observe-configure pattern for congestion or credit management.

## Control Flow
The file itself has no flow, but consumers would program the CGM mode through the configuration registers and read back `STS` to monitor the result while the main queue-manager block is active.

## Dependencies
There are no include dependencies. Operationally it depends on the main QM block because congestion management only matters relative to active queue scheduling.

## Integration Points
The primary integration point is `dcore0_mme_qm_regs.h`, which holds the broader queue state this tiny CGM sub-block influences.

## Risks
Because the block is tiny, the risk is not complexity but under-documentation: three generic names make it easy to misuse the wrong config register or miss required sequencing between `CFG` and `CFG1`.

## Test/Build Signals
Useful signals are queue-stress runs that show `STS` changes under load and register read/write tests that confirm the three-address CGM window is reachable.

