# Research: sources/linux/drivers/char/agp/via-agp.c

## Purpose
`via-agp.c` is the AGPGART bridge driver for VIA host chipsets. It supports both older VIA AGP register layouts and newer VIA AGP 3 layouts, with runtime switching based on bridge generation and compatibility-mode status.

## Important APIs and Data Structures
- Legacy bridge operations are `via_fetch_size()`, `via_configure()`, `via_cleanup()`, and `via_tlbflush()`.
- AGP 3 operations are `via_fetch_size_agp3()`, `via_configure_agp3()`, `via_cleanup_agp3()`, and `via_tlbflush_agp3()`.
- `via_driver` and `via_agp3_driver` are the two bridge descriptors.
- `via_agp_device_ids[]` maps many VIA host bridge IDs to user-facing chipset names.
- `check_via_agp3()` inspects the `VIA_AGPSEL` register to determine whether the bridge is in AGP 2 compatibility mode or native AGP 3 mode.

## Control Flow
- Probe requires AGP capability, identifies the chipset name from the table order, allocates a bridge, defaults to the legacy driver, then optionally switches to the AGP 3 descriptor based on disguised KT400 logic or AGP version/AGPSEL register inspection.
- Legacy configure writes aperture size, aperture base, enables GART control, and programs ATTBASE with low bits set.
- AGP 3 configure writes the GATT base to `VIA_AGP3_ATTBASE` and enables both GTLB and aperture bits in `VIA_AGP3_GARTCTRL`.
- Resume re-runs the configure function corresponding to whichever bridge descriptor probe selected.

## Dependencies
- Depends on AGP core helpers, PCI config-space access, and AGP 3 generic aperture-size definitions from `generic.c`.
- The bridge-name mapping relies on the ordering relationship between `via_agp_device_ids[]` and `agp_via_pci_table[]`.

## Integration Points
- Delegates all GATT allocation and page insertion/removal to generic AGP helpers.
- Uses AGP version detection from the generic core to decide between legacy and AGP 3 behavior.

## Risks
- The driver-selection model depends on table ordering and on subtle AGPSEL semantics, making it easy to misclassify a chipset.
- `via_agp3_driver` sets AGP 3 behavior but still uses the AGP core interface, so bridge generation assumptions are split across this file and `generic.c`.
- The KT400 disguise workaround shows that PCI ID alone is not sufficient for some hardware.

## Test/Build Signals
- Runtime logs identify the VIA chipset and, indirectly, whether AGP 3 mode was chosen.
- Resume path is a good signal because it exercises the persisted driver selection rather than reprobing.
- There are no self-tests; meaningful validation is correct bridge registration and stable suspend/resume reconfiguration.
