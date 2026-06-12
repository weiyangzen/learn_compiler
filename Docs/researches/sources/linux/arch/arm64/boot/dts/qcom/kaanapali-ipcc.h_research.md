# Research: sources/linux/arch/arm64/boot/dts/qcom/kaanapali-ipcc.h

## Purpose
This header defines IPCC identifiers for the Qualcomm Kaanapali platform. It fills the same role as the Glymur header but with Kaanapali-specific physical, compute, peripheral, and fence channel numbering.

## Important APIs/data structures
The macro families are `IPCC_MPROC_*`, `IPCC_COMPUTE_L0_*`, `IPCC_COMPUTE_L1_*`, `IPCC_PERIPH_*`, and `IPCC_FENCE_*`. The fence namespace is notable because it exposes synchronization-oriented endpoints distinct from ordinary mailbox transport channels.

## Control flow
There is no executable logic. DTS consumers include this file and embed constants into mailbox or fence-related properties.

## Dependencies
It depends on Kaanapali bindings and drivers honoring the same numbering. The presence of dedicated CAM, DCP, VPU, and fence IDs shows coupling to multiple remote compute fabrics.

## Integration points
The header integrates with Kaanapali SoC/board DTS files, mailbox controller consumers, and any subsystem using hardware fences or cross-processor signaling.

## Risks
Namespace confusion is the main risk: the same subsystem can appear in mproc, compute, peripheral, and fence tables with different numbers. A board DTS can compile successfully while targeting the wrong channel class.

## Test/build signals
Compilation only proves that macros exist. Real validation comes from remote communication, fence signaling, and subsystem bring-up on Kaanapali-based boards.
