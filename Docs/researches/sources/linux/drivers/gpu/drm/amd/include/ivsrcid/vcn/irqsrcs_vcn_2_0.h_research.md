# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_2_0.h

## Purpose
This header extends the VCN interrupt source map for VCN 2.0-era blocks. It covers UVD-compatible encode/system-message interrupts, JPEG encode/decode interrupts, and VCN 2.6 poison interrupt IDs.

## Important APIs/Data Structures
The file exports `VCN_2_0__SRCID__...` macros for UVD encoder general-purpose (`119`), UVD encoder low-latency (`120`), UVD system message (`124`), JPEG encode (`151`), and JPEG decode (`153`). It also defines `VCN_2_6__SRCID_UVD_POISON` (`160`), `VCN_2_6__SRCID_DJPEG0_POISON` (`161`), and `VCN_2_6__SRCID_EJPEG0_POISON` (`162`).

## Control Flow
The header has no executable behavior. It supports interrupt-driven control flow where VCN/JPEG hardware events are decoded from vector source IDs and routed to completion, message, or poison-error handling.

## Dependencies
The header has only an include guard and no external includes.

## Integration Points
Integration points include VCN 2.0 video interrupt setup, JPEG ring interrupt handling, firmware/system message handling, and poison/error reporting for VCN 2.6-related users that share this header.

## Risks
The mixed `VCN_2_0` and `VCN_2_6` prefixes in one file require care in consumer code. Poison interrupts are error paths, so a mismatch may only surface under rare reliability events. JPEG encode and decode IDs are close but not adjacent, which reduces but does not remove misrouting risk.

## Test/Build Signals
Compile checks validate macro availability. Runtime signals include VCN encode completion, JPEG encode/decode interrupt handling, and poison/error injection or platform error reports that verify the `160` through `162` source IDs.
