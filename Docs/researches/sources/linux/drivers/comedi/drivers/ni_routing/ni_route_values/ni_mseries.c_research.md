# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_route_values/ni_mseries.c

## Purpose

This file is the most extensive NI route-value table in the subset. It describes M-series register encodings for a wide set of PFI, RTSI, counter, analog, digital, timing, and board-level signals, including the subselect variants needed for some counter-source muxes.

## Important APIs/data structures

- `const struct family_route_values ni_mseries_route_values` exports the family matrix with `.family = "ni_mseries"`.
- The sparse `register_values` table uses `B()` indexing and `I/U()` status marks throughout.
- The `GATE SELECT NOTE` explains that some `CtrAux` and `CtrArmStartTrigger` encodings are undocumented and inferred.
- `Gi_SRC(val, subsel)` is used for cases such as `U(Gi_SRC(20, 1))`, preserving the M-series-specific subselect semantics.
- Destinations include wide PFI coverage, `NI_RTSI_BRD()` channels, counter source/gate/aux/A/B/Z paths, trigger lines, AI/AO timing signals, digital sample clocks, `NI_MasterTimebase`, and `NI_RGOUT0`.

## Control flow

The file itself is table-driven data. Runtime and tooling code locate the M-series family, then perform matrix lookups by destination and source. The important control-flow nuance is interpretive: callers should not treat all populated entries equally because many are `U(...)` or explicitly described as guesses sourced from vendor examples or manuals rather than confirmed implementation.

## Dependencies

- `../ni_route_values.h` for marks, indexing, and `Gi_SRC()`.
- `"all.h"` for the generated extern layout.
- NI routing consumers and the conversion tools that understand `I/U` metadata.

## Integration points

- Registered through `ni_all_route_values[]`.
- Paired with M-series board/device route tables and with `ni_stc.h` definitions for actual programming.
- The conversion pipeline relies on this file heavily because it contains both ordinary values and subselect-encoded values that must survive round-tripping.

## Risks

- This file contains documented uncertainty: comments explicitly call some values “just a guess” and refer back to the `GATE SELECT NOTE`.
- A large portion of the matrix is present but not implemented in NI modules, so consumers must honor `U(...)` rather than just checking for nonzero cells.
- Because it is the largest family table, stale generated data or accidental hand edits would be difficult to review manually.

## Test/build signals

- Any tooling that exports and reimports route values should be exercised against the `Gi_SRC()` cases, because they are a distinctive M-series encoding path.
- The repeated `PXI_Star`, `ChangeDetectionEvent`, and counter-gate entries provide good regression checkpoints across many destinations.
- Comments pointing to MHDDK examples and user manuals are strong signals that hardware validation matters here more than pure compile-time success.
