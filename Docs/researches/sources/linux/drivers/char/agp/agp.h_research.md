# Research: sources/linux/drivers/char/agp/agp.h

## Purpose
This header defines the private AGP bridge abstractions used by the AGPGART backend and chipset-specific drivers. It describes aperture-size formats, bridge-driver callbacks, bridge state, device ID metadata, and helper function prototypes shared across the AGP subsystem.

## Important APIs/data structures
- Aperture descriptors:
  - `enum aper_size_type`
  - `struct aper_size_info_8`
  - `struct aper_size_info_16`
  - `struct aper_size_info_32`
  - `struct aper_size_info_lvl2`
  - `struct aper_size_info_fixed`
- Page/GATT support:
  - `struct gatt_mask`
- Core bridge abstractions:
  - `struct agp_bridge_driver`
  - `struct agp_bridge_data`
  - `struct agp_device_ids`
- Backend helper prototypes such as `agp_alloc_bridge()`, `agp_add_bridge()`, `agp_generic_create_gatt_table()`, `agp_generic_insert_memory()`, `agp3_generic_configure()`, and `agp_generic_find_bridge()`.

## Control flow
- This file contains no executable flow, but it defines the callback table that each chipset driver fills and the state object the backend core initializes, configures, and cleans up.
- Backend code uses the function pointers in `struct agp_bridge_driver` to sequence fetch-size, GATT allocation, configure, insert/remove memory, and cleanup operations.

## Dependencies
- Depends on public AGP backend types from `<linux/agp_backend.h>` and arch-specific `asm/agp.h`.
- Included by the AGP backend core and all chipset drivers in this subset.

## Integration points
- This header is the private contract binding `backend.c` to chipset files like `ali-agp.c`, `amd64-agp.c`, and `efficeon-agp.c`.
- It also bridges architecture-specific helpers such as Alpha VM fault operations and AMD NB/GART logic into the common backend model.

## Risks
- The callback table is large and partly optional; backend/chipset mismatches can compile but fail at runtime.
- Several fields are legacy AGP-specific concepts with subtle ownership and lifetime rules, so maintaining correctness requires subsystem knowledge.

## Test/build signals
- Compile success across backend and chipset drivers is the immediate signal.
- Runtime signals are successful bridge allocation, proper aperture-size detection, and working insert/remove memory paths using the callbacks defined here.
