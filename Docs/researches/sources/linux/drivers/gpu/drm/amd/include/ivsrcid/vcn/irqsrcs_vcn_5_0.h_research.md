# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/vcn/irqsrcs_vcn_5_0.h

## Purpose
This header defines the VCN 5.0 interrupt source ID map. It covers UVD-compatible trap, encode, and system-message sources; JPEG encode/decode sources; extended JPEG decode engine IDs; and poison events.

## Important APIs/Data Structures
The macro API includes `VCN_5_0__SRCID__UVD_TRAP` (`114`), encoder general-purpose (`119`), encoder low-latency (`120`), system message (`124`), JPEG encode (`151`), JPEG decode (`153`), JPEG1 decode (`149`), JPEG2 decode (`151`), JPEG3 through JPEG7 decode (`171` through `175`), JPEG8 decode (`177`), JPEG9 decode (`178`), and poison IDs `160` through `162`.

## Control Flow
There is no executable logic. The definitions support interrupt dispatch code that receives a VCN 5.0 source ID and chooses a video, JPEG, trap, message, or poison handling path.

## Dependencies
The header is self-contained and protected by `__IRQSRCS_VCN_5_0_H__`. It uses an SPDX MIT tag plus copyright text.

## Integration Points
Integration points are VCN 5.0 interrupt setup, JPEG multi-engine ring handling, firmware message handling, trap handling, and poison/error reporting. The extended JPEG8 and JPEG9 IDs indicate this source table supports more decode engines than the VCN 4.0 header.

## Risks
JPEG2 decode shares source ID `151` with JPEG encode, so dispatch code may need additional context to disambiguate. Extended JPEG engine IDs must stay aligned with hardware capabilities; handling an unavailable engine or missing an available one can break completion signaling.

## Test/Build Signals
Compilation validates macro names. Runtime signals should include VCN 5.0 encode/decode workloads across available JPEG engines, UVD trap/system-message handling, and poison-event decode where hardware or tests can generate those interrupts.
