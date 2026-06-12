# Research: sources/linux/drivers/usb/cdns3/drd.h

## Purpose
`drd.h` defines Cadence CDNS3/CDNSP DRD register layouts, bit masks, version identifiers, and helper prototypes for OTG/dual-role hardware control.

## Important APIs/Data Structures
The header declares three hardware register structs: `struct cdns3_otg_regs` for CDNS3 v1, `struct cdns3_otg_legacy_regs` for v0, and `struct cdnsp_otg_regs` for CDNSP v2. Common access is represented by `struct cdns_otg_common_regs` and `struct cdns_otg_irq_regs`. Macros describe command bits (`OTGCMD_*`), interrupt bits (`OTGIEN_*`), status bits (`OTGSTS_*`), state fields, override bits, suspend controls, PHY reset configuration, DID checks, and ID pin values.

## Control Flow
No executable flow exists in the header. It guides `drd.c` in choosing register layout, issuing host/device bus requests or drops, enabling OTG interrupts, polling ready bits, and interpreting strap pins.

## Dependencies
It includes Linux OTG definitions and `core.h` for `struct cdns`. The prototypes assume Linux PHY, IO, and role-management implementations are present in the corresponding C files.

## Integration Points
`core.c`, `host.c`, and gadget-side code include this header to invoke DRD transitions. Version-specific macros are used when platform glue and core logic need to distinguish CDNS3 from CDNSP behavior.

## Risks
Bit definitions encode hardware contracts; mistakes cause hard-to-debug mode switching, interrupts, or power-state failures. Some status bit meanings differ between CDNS3 and CDNSP, so code must select the correct macro based on `cdns->version`. Register structs are memory-mapped layouts and cannot tolerate padding or field-order changes.

## Test/Build Signals
Compile-time signals are references resolving from all CDNS3/CDNSP objects. Runtime signals are indirect: correct DID detection, correct strap interpretation, successful ready-bit polling, and correct ID/VBUS behavior under OTG cable events.
