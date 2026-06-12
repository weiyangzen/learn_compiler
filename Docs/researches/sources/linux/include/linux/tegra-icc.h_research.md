# Research: sources/linux/include/linux/tegra-icc.h

## Purpose
Defines Tegra interconnect client categories and BPMP memory-controller client IDs used for bandwidth or interconnect requests.

## Important APIs/Data Structures
`enum tegra_icc_client_type` classifies clients as non-isoc, display, VI, audio, VIFAL, or none. `TEGRA_ICC_BPMP_*` constants assign BPMP-visible client IDs for CPU clusters, GPU, display, VI, EQOS, PCIe controllers, accelerators, storage, XUSB, multimedia engines, and related blocks.

## Control Flow
There is no executable control flow in this header. Tegra interconnect or memory-controller code uses the constants as stable identifiers when mapping Linux clients to BPMP firmware requests.

## Dependencies
The header is self-contained and only uses enum and macro definitions.

## Integration Points
Tegra BPMP firmware interfaces, memory controller drivers, and interconnect providers consume these IDs to request or describe bandwidth.

## Risks
The numeric constants are firmware contract values. Renumbering or reusing IDs would route requests to the wrong hardware client. New SoC support must preserve existing values.

## Test/Build Signals
Build tests catch include availability. Platform validation should verify BPMP bandwidth requests for display, GPU, PCIe, storage, and accelerator clients use expected IDs.
