# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/ext_caps.h

## Purpose
This header declares the MIPI I3C HCI extended capability parser and defines known MIPI vendor IDs used by that parser.

## Important APIs/Data Structures
`MIPI_VENDOR_NXP` identifies NXP vendor capability handling. `i3c_hci_parse_ext_caps(struct i3c_hci *hci)` is the public parser entry point.

## Control Flow
The core calls the parser after discovering the extended-capability register base. The parser may update fields and quirks in `struct i3c_hci`.

## Dependencies
It depends on `struct i3c_hci` being visible to including C files through `hci.h`. The implementation uses standard Linux bitfield and MMIO helpers.

## Integration Points
`core.c` includes this header to parse capabilities during hardware initialization. `ext_caps.c` implements the declaration and uses `MIPI_VENDOR_NXP` for quirk and vendor-specific table matching.

## Risks
The header currently exposes only one vendor ID and one parser API, so all extended-capability side effects are implicit through `struct i3c_hci`. Adding new consumers may require more explicit feature state.

## Test/Build Signals
Compile coverage is provided by `core.c` and `ext_caps.c`. Runtime signals are successful HCI initialization when `EXTCAPS_regs` is present and correct quirk updates for known vendor IDs.
