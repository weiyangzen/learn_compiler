# Research: sources/linux/drivers/clk/clk-scmi.c

## Purpose
This driver exposes SCMI Clock Protocol clocks to the Linux common clock framework. It dynamically adapts each registered clock's operations to the features that SCMI firmware reports, including optional state control, rate control, parent switching, duty-cycle control, and atomic transport support.

## Important APIs/Data Structures
`struct scmi_clk` stores the SCMI clock ID, protocol handle, firmware-reported `scmi_clock_info`, optional parent-data array, and `clk_hw`. A small bitmap-based feature model in `enum scmi_clk_feats` drives `scmi_clk_ops_select()`, which either reuses or allocates a custom `clk_ops` table with the exact supported callbacks. Core operations are thin wrappers around `scmi_clk_proto_ops` methods such as `rate_get`, `rate_set`, `enable`, `disable`, `state_get`, `parent_get`, `parent_set`, and OEM config accessors for duty cycle.

## Control Flow
`scmi_clocks_probe()` gets the SCMI Clock Protocol handle, asks firmware for the clock count, allocates a onecell provider and one `struct scmi_clk` per ID, determines whether the underlying transport supports atomic transactions, and then iterates through all clocks. For each valid clock it fetches firmware metadata, selects or allocates a matching `clk_ops` table, builds parent-data references from SCMI parent IDs, registers the clock, and sets its min/max rate range from either a discrete list or a linear range. Finally it publishes the onecell OF provider.

## Dependencies
The driver depends on the SCMI bus, SCMI protocol helpers, OF provider registration, and the common clock framework. It also uses 64-bit division helpers because SCMI rates are treated as 64-bit values even though the common clock API surface is mostly `unsigned long`.

## Integration Points
Integration is through the SCMI device created for `SCMI_PROTOCOL_CLOCK`. Any Linux consumer using the SCMI clock provider gets a normal `clk_hw_onecell_data` view, but the implementation remains firmware-backed. Parent relationships are also imported from firmware, not from DT-local topology.

## Risks
Capability-driven `clk_ops` selection is powerful but subtle; bugs can appear when transport atomicity, enable latency, and firmware-forbidden operations interact. The file uses a global `scmi_proto_clk_ops` pointer, which is harmless for typical singleton protocol instances but conceptually broader than per-device state. If firmware reports incomplete clock info, the driver silently nulls specific `hws[]` entries and continues, so missing clocks may be easy to overlook.

## Test/Build Signals
Build integration is through `module_scmi_driver()` and the SCMI device ID table. Runtime quality signals are successful protocol acquisition, sensible clock counts, and debug logs showing registered clock names and whether atomic ops were enabled. There are no direct tests in the file; validation comes from SCMI firmware interoperability and correct common-clock behavior.
