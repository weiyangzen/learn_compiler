# Research: sources/linux/drivers/char/agp/uninorth-agp.c

## Purpose
`uninorth-agp.c` provides AGPGART support for Apple UniNorth and U3 host bridges. It handles PowerPC-specific GATT allocation, endian/format differences between UniNorth and U3 entries, AGP errata, and explicit suspend/resume hooks used by platform graphics drivers.

## Important APIs and Data Structures
- Chip-global state includes `uninorth_rev`, `is_u3`, `scratch_value`, and the `aperture` module parameter.
- Core callbacks are `uninorth_fetch_size()`, `uninorth_configure()`, `uninorth_tlbflush()`, `uninorth_cleanup()`, `uninorth_insert_memory()`, `uninorth_remove_memory()`, and `uninorth_agp_enable()`.
- Power-management helpers are `agp_uninorth_suspend()` and `agp_uninorth_resume()`.
- `uninorth_create_gatt_table()` and `uninorth_free_gatt_table()` allocate and map the GATT with `vmap()` over reserved pages.
- There are two bridge descriptors, `uninorth_agp_driver` and `u3_agp_driver`, with different aperture-size tables.

## Control Flow
- Probe validates AGP capability, matches the Apple bridge ID to a known chipset name, looks up the Open Firmware `uni-n` or `u3` node to learn revision, registers PM callbacks with the platform, allocates a bridge, selects the correct driver, and registers it.
- `uninorth_fetch_size()` either parses the user-supplied `aperture=` parameter or falls back to a default size table entry.
- Configure writes the GART base/size register, forcibly sets `gart_bus_addr` to zero because the hardware reportedly mishandles nonzero aperture bus addresses, and for U3 also programs the dummy page register.
- Insert/remove program GATT entries directly in CPU memory, using little-endian 32-bit format for UniNorth and a shifted/valid-bit format for U3, then flush and invalidate the bridge TLB.
- Suspend disables AGP on masters and the bridge, stores the bridge command in `dev_private_data`, and shuts down GART; resume reenables AGP using the saved command.

## Dependencies
- Depends on AGP core helpers, Open Firmware/device tree lookup, PowerMac PM hooks, vmap/vunmap, PowerPC cache flush primitives, and UniNorth register definitions.
- Uses `cant_use_aperture = true`, so consumers are expected to rely on mapped memory rather than direct aperture assumptions.

## Integration Points
- Integrates with PowerMac platform PM through `pmac_register_agp_pm()`.
- Integrates with the generic AGP layer for bridge registration and generic page allocation, but replaces GATT allocation and memory insertion logic entirely.

## Risks
- The hardcoded `gart_bus_addr = 0` workaround is a hardware quirk with large blast radius if changed.
- Endianness and entry-format differences between UniNorth and U3 are easy to mishandle.
- PM state is stored in `bridge->dev_private_data`, overloading a field often used for unrelated private data in other drivers.

## Test/Build Signals
- Runtime logs identify the Apple chipset and any invalid aperture parameter fallback.
- PM correctness depends on out-of-band platform callbacks rather than normal PCI PM flow, so suspend/resume regressions may not be caught by generic testing.
- There are no self-tests; success is defined by bridge registration, correct GATT creation, and working suspend/resume on hardware.
