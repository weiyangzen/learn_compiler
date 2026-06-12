# Research: sources/linux/arch/arm/plat-orion/include/plat/addr-map.h

## Purpose
This header defines the configuration contract for Orion CPU/MBUS address window setup. It does not program hardware itself; instead it describes the data structures and setup entry points used by platform code that configures decode windows and DRAM targeting.

## Important APIs/data structures
- `extern struct mbus_dram_target_info orion_mbus_dram_info;`
- `struct orion_addr_map_cfg` describes controller-specific capabilities:
  - total window count
  - number of remappable windows
  - virtual base of the bridge/decode block
  - a hardware I/O coherency flag
  - optional callbacks for remap capability and config-register base computation
- `struct orion_addr_map_info` describes one programmed window:
  - window index
  - base
  - size
  - MBUS target and attribute
  - optional remap value
- Setup entry points:
  - `orion_config_wins`
  - `orion_setup_cpu_win`
  - `orion_setup_cpu_mbus_target`

## Control flow
- The header implies a layered setup flow:
  1. Platform code prepares an `orion_addr_map_cfg` describing the address decoder block.
  2. Platform code supplies one or more `orion_addr_map_info` records.
  3. Implementation code programs individual windows or applies a whole configuration set.
  4. DRAM target information is published through `orion_mbus_dram_info`.
- Optional callbacks in `orion_addr_map_cfg` allow platform variants to override default remap policy and register placement without changing higher-level callers.

## Dependencies
- Depends on MBUS data types being available at inclusion sites.
- Assumes Linux MMIO pointer types (`void __iomem *`) and fixed-width integer types.
- Fits conceptually with the PCIe support code, which also programs decode windows against MBUS/DRAM layout.

## Integration points
- The PCIe support code in this subset includes this header, so address-map abstractions are part of the platform's bus-window story even when not used directly in every file.
- Mach-specific code can build on these declarations to configure CPU-visible decode windows consistently across Orion variants.
- The callback hooks make this header the customization boundary between generic Orion address-window logic and SoC-specific register layouts.

## Risks
- `size`, `base`, and `remap` values are raw hardware programming inputs, so callers can create overlapping or invalid windows if validation is weak.
- The override callbacks increase flexibility but also increase the chance of variant-specific divergence from the default programming model.
- The header exposes `orion_mbus_dram_info` as global shared state, which can become a coupling point if multiple init paths assume ownership.

## Test/build signals
- Build confidence is mostly interface-level: any implementation using these declarations must compile with consistent struct layouts and callback signatures.
- Runtime validation should check:
  - correct window counts and remap eligibility
  - expected DRAM target publication
  - absence of decode conflicts after window programming
- Because this file is declaration-only, its immediate build signal is successful inclusion by platform and bus-setup code.
