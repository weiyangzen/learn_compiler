# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/uvd/irqsrcs_uvd_7_0.h

## Purpose
This header defines UVD 7.0 interrupt source IDs for video encode and system-message events. It gives video interrupt code symbolic names for the hardware vector source IDs.

## Important APIs/Data Structures
The exported macros are `UVD_7_0__SRCID__UVD_ENC_GEN_PURP` (`119`), `UVD_7_0__SRCID__UVD_ENC_LOW_LATENCY` (`120`), and `UVD_7_0__SRCID__UVD_SYSTEM_MESSAGE_INTERRUPT` (`124`). There are no structs or functions.

## Control Flow
The file itself has no control flow. Runtime flow is interrupt-driven: the UVD block raises an encode or system-message interrupt, the interrupt handler decodes the source ID, and these constants provide the expected IDs.

## Dependencies
The header is self-contained and protected by `__IRQSRCS_UVD_7_0_H__`.

## Integration Points
The constants integrate with UVD interrupt registration, fence signaling for video encode rings, and handling of UVD firmware/system messages. The values overlap with later VCN headers, which helps preserve continuity but requires IP-version-specific naming.

## Risks
Using the wrong macro can break video completion signaling or system-message handling. Since the general-purpose and low-latency encode IDs are adjacent, swapped IDs could produce subtle queue-class misreporting rather than an immediate build failure.

## Test/Build Signals
Builds validate only macro visibility. Functional signals include encode workload completion, low-latency encode interrupt delivery, and UVD system-message interrupt handling on hardware that uses the UVD 7.0 source table.
