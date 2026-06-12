# Research: sources/linux/drivers/dpll/zl3073x/prop.c

## Purpose
This file synthesizes Linux DPLL pin and device properties from cached hardware state plus optional firmware-node metadata. It is responsible for package labels, pin type classification, supported frequency lists, eSync capability flags, and per-channel DPLL type selection.

## Important APIs/Data Structures
The main public APIs are `zl3073x_pin_props_get()`, `zl3073x_pin_props_put()`, and `zl3073x_prop_dpll_type_get()`. The private helpers validate candidate frequencies, derive package labels, and locate the correct child firmware node for each logical pin.

## Control Flow
`zl3073x_pin_props_get()` allocates a property bundle, chooses default type/capabilities from pin direction, computes current frequency and phase granularity, derives package label, optionally locates a matching firmware node under `input-pins` or `output-pins`, and reads node metadata such as `label`, `connection-type`, `esync-control`, and `supported-frequencies-hz`. It always creates a frequency-range array starting with current frequency, then appends only firmware-specified frequencies that the hardware can actually represent.

## Dependencies
The file depends on `core.h` helpers for current hardware-derived frequency and enablement information, on `ref.c` factorization logic for input-frequency validation, and on the kernel firmware-property/fwnode APIs.

## Integration Points
`dpll.c` consumes these properties when creating Linux DPLL pins and when selecting DPLL type during device registration. Firmware node relationships used later for ref-sync pairing depend on the fwnode handles surfaced here.

## Risks
This file mixes firmware metadata with live hardware constraints, so stale or inaccurate DT/ACPI data can still be filtered but may produce surprising property sets. The code also has to mirror logical pin naming exactly, because package labels and `reg`-indexed child lookups are later used for userspace identity and fwnode-based pairing.

## Test/Build Signals
Runtime signals include correct pin labels, pin types, supported frequency lists, and DPLL type exposure. Build signals depend on property API availability and on coherent helper interfaces from `core.h`.
