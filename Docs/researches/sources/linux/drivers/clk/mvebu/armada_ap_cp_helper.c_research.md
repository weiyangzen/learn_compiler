# Research: sources/linux/drivers/clk/mvebu/armada_ap_cp_helper.c

## Purpose
- Provides a small helper to generate globally unique clock names for Armada AP/CP blocks based on the MMIO resource address.

## Important APIs/Data Structures
- `ap_cp_unique_name()` takes a device, device node, and base name, then formats `<resource-start>-<name>` using `devm_kasprintf()`.

## Control Flow
- If `name` is `NULL`, the helper returns `NULL`.
- Otherwise it resolves resource 0 from the target node and embeds its start address into the generated name.

## Dependencies
- Uses OF address translation and managed string allocation.

## Integration Points
- Called by AP806, CP110, and AP CPU clock drivers so that multiple replicated hardware instances can expose non-colliding clock names.

## Risks
- The helper assumes resource 0 exists and does not check the return code from `of_address_to_resource()`.
- Clock naming becomes address-dependent, so DT or address-map changes can alter visible clock names.

## Test/Build Signals
- Build signal: tiny shared helper object enabled through `ARMADA_AP_CP_HELPER`.
- Integration signal: essential for multi-instance AP/CP clock naming correctness.
