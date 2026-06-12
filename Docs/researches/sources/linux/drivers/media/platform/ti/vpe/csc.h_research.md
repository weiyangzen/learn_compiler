# Research: sources/linux/drivers/media/platform/ti/vpe/csc.h

## Purpose
`csc.h` defines register offsets, bit masks, state, and exported function prototypes for the TI VPE/VIP color-space converter helper.

## Important APIs/Data Structures
The `CSC_CSC00` through `CSC_CSC05` offsets identify six coefficient/control registers. Mask and shift macros describe packed fields for `A0/B0/C0/A1/B1/C1/A2/B2/C2/D0/D1/D2`, and `CSC_BYPASS` marks conversion bypass in register 5. `struct csc_data` stores the MMIO base pointer, resource, and owning platform device. Public functions cover register dumping, bypass setting, coefficient preparation, and resource-backed creation.

## Control Flow
The header contains no runtime control flow. It defines the register layout consumed by `csc.c` and by any caller that writes the prepared shadow register block to hardware.

## Dependencies
The header assumes kernel types such as `u32`, `void __iomem`, `struct resource`, `struct platform_device`, and V4L2 format structures are available through includers. It is paired directly with `csc.c`.

## Integration Points
Consumers include this header to create a CSC helper instance and prepare coefficients during VPE/VIP register programming. The register constants also provide a shared naming scheme for debug dumps and shadow-register payload construction.

## Risks
Masks and shifts must match hardware register layout; an incorrect field definition would corrupt color conversion. `CSC_BYPASS` shares `CSC_CSC05`, so callers must preserve coefficient fields while setting bypass. The header does not validate format compatibility; that responsibility lives in the implementation and callers.

## Test/Build Signals
Successful compilation of `csc.c` and its consumers validates type and macro availability. Runtime signals include correct coefficient register values in debug dumps and correct bypass/conversion behavior in VPE/VIP pipelines.
