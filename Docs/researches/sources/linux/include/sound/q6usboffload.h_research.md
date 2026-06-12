# Research: sources/linux/include/sound/q6usboffload.h

## Purpose
This header defines the Qualcomm QDSP6 USB audio offload parameter block shared with USB backend DAI link code.

## Important APIs/Data Structures
`struct q6usb_offload` contains a USB backend device pointer, allocated IOMMU domain pointer, USB interrupter number, and IOMMU stream ID.

## Control Flow
Platform or audio offload code fills the structure when configuring a USB backend DAI for DSP offload. The consumer uses the device, IOMMU domain, interrupt number, and SID to route USB audio traffic through the offload path.

## Dependencies
The header references `struct device`, `struct iommu_domain`, `u16`, and `u8` from includer context. It does not include those definitions itself.

## Integration Points
Qualcomm ASoC/QDSP6 USB offload components use this as a compact handoff between USB backend discovery and audio DAI configuration.

## Risks
The structure has no validation helpers, so callers must guarantee the IOMMU domain and interrupter number match the USB backend. Lifetime of the device and domain must cover the offload session.

## Test/Build Signals
Build signals are Qualcomm USB offload users compiling. Runtime signals include successful offload setup, valid IOMMU mapping, expected USB interrupter routing, and clean teardown of the domain/session.
