# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_4_0.h

## Purpose
This header defines interrupt source IDs for VCN 4.0 video, JPEG, and poison events. It expands earlier VCN coverage with UVD trap and multiple JPEG decode engine IDs.

## Important APIs/Data Structures
The exported constants include `VCN_4_0__SRCID__UVD_TRAP` (`114`), encoder general-purpose (`119`), encoder low-latency (`120`), system message (`124`), JPEG encode (`151`), base JPEG decode (`153`), JPEG1 decode (`149`), JPEG2 decode aliased to JPEG encode (`151`), JPEG3 through JPEG7 decode (`171` through `175`), and poison IDs for UVD, DJPEG0, and EJPEG0 (`160` through `162`). The file contains no functions or structs.

## Control Flow
No control flow is implemented. The constants are used by external interrupt handlers to route trap, encode, decode, message, and poison source IDs from VCN 4.0 hardware.

## Dependencies
The header is standalone with an include guard.

## Integration Points
The source IDs integrate with VCN 4.0 ring interrupt registration, JPEG multi-engine decode completion handling, UVD trap handling, firmware/system-message handling, and poison-event reporting.

## Risks
`VCN_4_0__SRCID__JPEG2_DECODE` is defined as an alias of `VCN_4_0__SRCID__JPEG_ENCODE`, so consumers must tolerate two semantic names resolving to source ID `151`. Multi-JPEG-engine decode routing is also sensitive to exact IDs; wrong mappings can signal the wrong ring or leave a completion unhandled.

## Test/Build Signals
Builds check the macro names. Runtime validation should cover UVD trap handling, encode completion, each available JPEG decode engine, and poison/event logging on hardware that reports the VCN 4.0 source IDs.
