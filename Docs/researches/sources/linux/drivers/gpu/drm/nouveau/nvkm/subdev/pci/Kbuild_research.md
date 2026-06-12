# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/Kbuild

## Purpose
Lists the PCI subdevice implementation objects built into nouveau's `nvkm-y` object set.

## Important APIs/Data Structures
The Kbuild object list includes common AGP/base/PCIe support and chip-specific files from NV04 through GH100.

## Control Flow
Kbuild reads each `nvkm-y +=` line and links the corresponding object into the nouveau driver build.

## Dependencies
Depends on the parent nouveau Kbuild and on all listed C files compiling under the selected kernel configuration.

## Integration Points
Ensures common PCI lifecycle code and per-chip PCI function tables are available to device constructors.

## Risks
Missing a chip object would break constructor resolution for that generation. Unconditional inclusion means code must internally handle absent AGP/PCIe features through preprocessor or runtime checks.

## Test/Build Signals
Primary signal is a complete nouveau build with all listed PCI objects linked.
