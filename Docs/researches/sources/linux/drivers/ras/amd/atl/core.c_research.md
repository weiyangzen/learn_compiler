# Research: sources/linux/drivers/ras/amd/atl/core.c

## Purpose
`core.c` owns AMD ATL module initialization and the top-level normalized-address to system-physical-address translation pipeline. It manages the global Data Fabric configuration, handles DRAM base and legacy MMIO hole adjustments, registers the decoder, and validates final translated addresses against DRAM limits.

## Important APIs/Data Structures
- Global `struct df_config df_cfg __read_mostly`.
- Address adjustment helpers: `add_base_and_hole()`, `remove_base_and_hole()`, `legacy_hole_en()`, and `get_base_addr()`.
- Translation API `norm_to_sys_addr()`.
- CPU match table `amd_atl_cpuids`.
- Module init/exit: `amd_atl_init()` and `amd_atl_exit()`.

## Control Flow
- `amd_atl_init()` requires an AMD Zen or SMCA CPU match and available AMD NB nodes, detects legacy DF indirect-access offsets, calls `get_df_system_info()`, pins the module with `__module_get()`, and registers `convert_umc_mca_addr_to_sys_addr` as the AMD ATL decoder.
- `norm_to_sys_addr()` initializes an `addr_ctx`, rejects unknown DF revisions, determines node ID, obtains the address map, denormalizes interleave bits, adds DRAM base/MMIO-hole either before or after dehashing depending on revision/mode, dehashes address bits, validates the final address against the map limit, and returns the system address or `-EINVAL`.
- `check_for_legacy_df_access()` sets `df_cfg.flags.legacy_ficaa` for pre-family-19h and selected family-19h model ranges.
- Exit unregisters the decoder, mainly for forced unload/testing.

## Dependencies
- Internal ATL helpers declared in `internal.h`: system discovery, node determination, address map lookup, denormalization, dehashing, and UMC MCA conversion.
- AMD NB infrastructure and x86 CPU feature matching.
- Linux RAS decoder registration from `<linux/ras.h>`.
- Register-field macros for base, limit, control, and hole bits.

## Integration Points
- Registers with the broader RAS layer through `amd_atl_register_decoder()`.
- Called by UMC/MCA error handling through `convert_umc_mca_addr_to_sys_addr()`.
- Supplies `df_cfg` to access, dehash, denormalization, map, system, and UMC code.

## Risks
- `norm_to_sys_addr()` checks `legacy_hole_en(&ctx)` before `ctx.map` is populated, so behavior depends on zero-initialized map fields at that point.
- Module refcount is deliberately incremented to make unload difficult; forced unload is needed for exit testing.
- Incorrect late-hole ordering for a revision or interleave mode can produce wrong physical addresses.
- Address-limit validation depends on map limit fields being decoded for the correct DF revision.

## Test/Build Signals
- Module prints `AMD Address Translation Library initialized` on successful init.
- Init returns `-ENODEV` on nonmatching CPUs or missing AMD NB nodes.
- Translation tests should cover DF2, DF3/3.5, DF4, DF4.5, legacy-hole, late-hole, no-interleave, hashed, and non-power-of-two modes.
