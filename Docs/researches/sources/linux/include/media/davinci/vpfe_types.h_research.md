# Research: sources/linux/include/media/davinci/vpfe_types.h

## Purpose
This header defines kernel-only platform data for Texas Instruments DaVinci VPFE capture hardware interfaces. It describes the external video bus type and sync polarities needed by board or platform code.

## Important APIs/Data Structures
- `enum vpfe_pin_pol` defines positive and negative pin polarity.
- `enum vpfe_hw_if_type` enumerates supported VPFE interface types: BT.656, BT.1120, raw Bayer, external-sync YCbCr 8/16-bit, and 10-bit BT.656.
- `struct vpfe_hw_if_param` groups interface type with horizontal and vertical sync polarity.

## Control Flow
There is no executable flow in this header. Platform code fills `vpfe_hw_if_param`, and the VPFE driver consumes it during device initialization to program bus mode and sync polarity.

## Dependencies
The exported definitions are wrapped in `#ifdef __KERNEL__`, so they are intended only for kernel builds. The header does not include other headers directly.

## Integration Points
It integrates board/platform descriptions with the DaVinci VPFE capture driver. It also aligns with V4L2 capture pipeline setup where the host interface must match sensor or decoder output.

## Risks
Incorrect interface type or polarity produces capture sync failures or corrupted frames. Because this is platform data, errors may only appear on affected boards. The kernel-only guard means userspace cannot rely on these definitions.

## Test/Build Signals
Build validation is compilation of DaVinci VPFE platform users. Runtime signals include successful sensor/decoder capture on each bus mode, correct field/frame sync, and no polarity-related frame tearing or blank capture.
