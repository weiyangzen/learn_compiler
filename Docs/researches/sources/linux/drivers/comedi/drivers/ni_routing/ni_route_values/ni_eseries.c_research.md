# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_route_values/ni_eseries.c

## Purpose

This file encodes the E-series family’s route-register values. It translates NI global signal names into DAQ-STC mux values for E-series routing destinations and documents a few family-specific caveats that differ from newer M-series hardware.

## Important APIs/data structures

- `const struct family_route_values ni_eseries_route_values` is the exported table.
- The family name is `"ni_eseries"`.
- The matrix covers PFI outputs, RTSI trigger lines, `NI_RTSI_BRD()` muxes, counter source/gate selections, `NI_MasterTimebase`, and `NI_RGOUT0`.
- Many entries use symbolic constants like `NI_PFI_OUTPUT_AI_START1` and `NI_RTSI_OUTPUT_RTSI_OSC`, which tie the table directly to DAQ-STC-defined bit encodings.
- Large counter-source sections are marked `U(...)` with comments stating they are not currently implemented in NI modules.

## Control flow

Like other family tables, this file is lookup data rather than executable logic. Callers resolve the family, index destination/source cells, and then either program hardware with the raw value or reject the route if the cell is absent or marked unsupported. The file-level note that `TRIGGER_LINE(6)` is generally not connected to `RTSI(6)` materially affects how a caller should interpret broad-looking route availability.

## Dependencies

- `../ni_route_values.h` and `"all.h"`.
- Register/value constants supplied through the NI driver headers, especially DAQ-STC-related symbolic values.
- The broader NI routing core that pairs family-level register values with board-specific legality.

## Integration points

- Listed in `ni_all_route_values[]`.
- Used by tooling to emit CSV and Python forms of the route matrix.
- Closely related to `ni_stc.h`, because many numeric encodings correspond to STC mux layouts documented there.

## Risks

- The file contains both supported and unsupported paths, so presence in the matrix does not always imply runtime support.
- The special note about `TRIGGER_LINE(6)` not matching `RTSI(6)` is easy to overlook and can cause subtle board-level misunderstandings.
- Comments indicate some symbols were included because data existed in NI documentation even when nothing is implemented for them locally.

## Test/build signals

- `NI_MasterTimebase` and `NI_RGOUT0` entries are good family-specific smoke-test points because they differ from the simpler PFI/RTSI cases.
- Route serialization through the generator tools should preserve `I/U` markings and symbolic register encodings.
- The family string and extern symbol must remain consistent with the generated aggregator files.
