# Research: sources/linux/drivers/char/agp/intel-agp.h

## Purpose
`intel-agp.h` is the shared Intel AGP/GTT register and PCI ID definition header. It centralizes chipset register offsets, bitfields, aperture/GTT constants, and device IDs used by both `intel-agp.c` and `intel-gtt.c`.

## Important APIs and Data Structures
- There are no functions in this header; its API surface is the macro set.
- Register offset groups include classic AGP bridge registers (`INTEL_APSIZE`, `INTEL_ATTBASE`, `INTEL_AGPCTRL`), GMCH/GTT MMIO offsets (`I810_PGETBL_CTL`, `I965_PGETBL_CTL2`, `GFX_FLSH_CNTL`), and chipset-specific error/control registers.
- Memory layout/bitfield macros describe stolen-memory sizing (`I855_GMCH_GMS_*`, `G33_GMCH_GMS_*`, `INTEL_GMCH_GMS_*`) and page-table sizing for later generations.
- The bottom section enumerates host bridge and integrated graphics PCI IDs used by Intel AGP and fake-AGP/GTT probe tables.

## Control Flow
- This file does not implement control flow itself, but it drives control flow in the companion C files by defining which register offsets are read or written and which PCI IDs match each driver table entry.

## Dependencies
- Depends only on preprocessor use by consumers; it has no include-time logic beyond the header guard.
- Consumers are `intel-agp.c` and `intel-gtt.c`, both of which expect these macro names to stay stable.

## Integration Points
- `intel-agp.c` uses the bridge-side offsets and host bridge IDs.
- `intel-gtt.c` uses both bridge-side and integrated-graphics-side offsets, plus stolen-memory and GTT sizing bitfields.
- Because the header mixes old AGP bridge and newer GMCH/GTT definitions, it acts as the contract between the legacy AGPGART layer and Intel integrated graphics support.

## Risks
- Incorrect offsets or bit masks here would break multiple drivers at once and would be hard to localize because the header has no runtime checks.
- The file combines many chipset generations in one namespace, so accidental reuse of a similar-looking constant on the wrong generation is a realistic maintenance hazard.
- Device ID coverage determines probe reachability; removing or mislabeling one ID changes which path the runtime takes.

## Test/Build Signals
- Build-time signal is straightforward: both Intel C files compile against this header.
- Runtime signal is indirect: successful PCI ID matching, correct aperture/GTT sizing, and correct stolen-memory detection all depend on these definitions being accurate.
