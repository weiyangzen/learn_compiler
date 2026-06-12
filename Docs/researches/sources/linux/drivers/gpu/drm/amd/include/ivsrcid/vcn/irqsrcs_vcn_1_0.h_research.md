# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_1_0.h

## Purpose
This header names VCN 1.0 interrupt source IDs for UVD-compatible encoder and system-message events. It supports the transition from UVD naming to VCN IP while retaining the underlying source meanings.

## Important APIs/Data Structures
The exported macros are `VCN_1_0__SRCID__UVD_ENC_GENERAL_PURPOSE` (`119`), `VCN_1_0__SRCID__UVD_ENC_LOW_LATENCY` (`120`), and `VCN_1_0__SRCID__UVD_SYSTEM_MESSAGE_INTERRUPT` (`124`). There are no C data structures or functions.

## Control Flow
There is no executable control flow. VCN interrupt handling code uses these definitions when decoding an interrupt vector from encoder or system-message sources.

## Dependencies
The file is self-contained and protected by `__IRQSRCS_VCN_1_0_H__`.

## Integration Points
The macros integrate with VCN 1.0 interrupt registration, firmware message handling, and encode queue completion paths. They align numerically with UVD 7.0 definitions while using a VCN-versioned prefix.

## Risks
Because the names retain `UVD` in the source macro body, code reviewers must distinguish historical block naming from actual VCN IP version selection. Incorrect IP-version include use could hide mismatched feature coverage.

## Test/Build Signals
Build coverage is limited to macro availability. Runtime validation should exercise VCN 1.0 encode and system-message paths and verify that source IDs `119`, `120`, and `124` are decoded correctly.
