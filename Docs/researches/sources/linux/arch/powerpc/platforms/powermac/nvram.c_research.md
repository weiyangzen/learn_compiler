# Research: sources/linux/arch/powerpc/platforms/powermac/nvram.c

## Purpose
This file implements PowerMac NVRAM access across multiple hardware styles: Core99 dual-bank flash, direct-mapped PPC32 NVRAM, indirect-addressed NVRAM, and PMU-backed fallback access. It also locates logical partitions used for Open Firmware properties and XPRAM data.

## Important APIs and Data Structures
- `struct chrp_header` and `struct core99_header`: on-media partition and metadata layouts.
- Global state for mappings and policy: `nvram_data`, `nvram_image`, `is_core_99`, `core99_bank`, `nvram_partitions`, and `nv_lock`.
- Core99 helpers: `core99_check`, `core99_calc_adler`, `core99_nvram_sync`, `core99_nvram_setup`.
- Flash backend hooks: `core99_write_bank` and `core99_erase_bank`, assigned to Sharp/Micron or AMD implementations.
- Public/registered interfaces: `pmac_nvram_init`, `pmac_get_partition`, `pmac_xpram_read`, and `pmac_xpram_write`.
- The file populates `ppc_md.nvram_*` callbacks for byte, bulk, size, sync, and shutdown operations.

## Control Flow
`pmac_nvram_init` finds the `nvram` node, obtains address resources, detects Core99 flash via compatibility, and then selects the matching access backend. Core99 setup maps both banks, validates each bank through signature, checksum, and Adler checksum, chooses the newer generation, copies it into `nvram_image`, and installs sync/shutdown callbacks. `core99_nvram_sync` compares the shadow image against the active bank, updates generation and checksums, flips to the other bank, erases it, and writes the new image. Non-Core99 PPC32 paths use direct, indirect, or PMU command-based byte access. `lookup_partitions` then derives offsets for OF, XPRAM, and NR partitions.

## Dependencies
- OF address parsing and compatibility checks.
- PMU request/completion support for fallback NVRAM access.
- `memblock_alloc_or_panic`, MMIO accessors, and the PowerPC machine descriptor `ppc_md`.
- `pmac_newworld` and `sys_ctrler` influence partitioning and backend selection.

## Integration Points
- `setup.c` calls `pmac_nvram_init()` during machine setup when NVRAM support is enabled.
- Global PowerPC machine descriptor callbacks installed here are consumed by generic NVRAM and shutdown paths.
- Exported XPRAM helpers support legacy PowerMac consumers that expect partition-relative byte access.

## Risks
- Flash sync is timing- and hardware-specific; erase/write routines spin with large timeout loops and validate contents after every operation.
- Core99 uses a shadow-copy plus bank-flip scheme, so corrupted generation/checksum handling can select the wrong bank or overwrite a good copy.
- The PMU fallback path behaves differently depending on `system_state`, mixing completion waits with polling.
- Comments note missing support for OF persistent properties.

## Test/Build Signals
- PPC32-only backend variants are guarded by `CONFIG_PPC32`; PMU fallback additionally requires `CONFIG_ADB_PMU`.
- Successful boot-time detection of the `nvram` node and installed `ppc_md.nvram_*` callbacks is the primary integration signal.
- Runtime validation comes from correct partition offsets, stable reads/writes, and clean shutdown-time `core99_nvram_sync` on NewWorld systems.
