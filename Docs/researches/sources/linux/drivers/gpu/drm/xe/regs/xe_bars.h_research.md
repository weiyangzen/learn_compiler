# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_bars.h

## Purpose
This header defines PCI BAR indices used by Xe for MMIO/GTT and local-memory apertures.

## Important APIs/data structures
- `GTTMMADR_BAR` identifies the GTT/MMIO BAR.
- `LMEM_BAR` identifies the local memory BAR.
- `VF_LMEM_BAR` identifies the VF local memory BAR.

## Control flow
There is no executable control flow. PCI resource code uses these constants when requesting and mapping BARs.

## Dependencies
The header has no includes.

## Integration points
Xe PCI probe, MMIO setup, VRAM mapping, and SR-IOV VF memory setup use these BAR indices to access hardware resources.

## Risks
BAR numbering is platform/PCI ABI. Using the wrong BAR can map the wrong resource or fail probe. VF and PF paths must select the correct local-memory BAR.

## Test/build signals
Build signal is inclusion by PCI resource code. Runtime signals include successful BAR request/map logs, working MMIO access, and correct VRAM aperture discovery for PF and VF devices.
