# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.h

## Purpose

This header defines the SMU8 private backend state, scratch-entry identifiers, scratch buffer sizing constants, and small metadata structures used by `smu8_smumgr.c` to build firmware task lists and manage SMU scratch memory.

## Important APIs/Data Structures

- `MAX_NUM_FIRMWARE` and `MAX_NUM_SCRATCH`: fixed capacities for firmware buffer metadata and scratch entries.
- Scratch-size constants for non-GFX clock-gating, golden settings, SDMA metadata, and IH metadata.
- `SMU_EnabledFeatureScoreboard_SclkDpmOn`: feature bit used to report whether SCLK DPM is active.
- `enum smu8_scratch_entry`: logical ids for firmware images, RLC save/restore buffers, DMCU images, power profiling data, MMIO register data, and the SMU8 fusion clock table.
- `struct smu8_buffer_entry`: records size, GPU address, CPU mapping, scratch/firmware id, and BO handle for one buffer.
- `struct smu8_register_index_data_pair` and `struct smu8_ih_meta_data`: metadata shape used for IH register restore tasks.
- `struct smu8_smumgr`: private backend object containing TOC indices, used-byte counters, BO-backed buffers, driver firmware entries, metadata buffers, and scratch buffers.

## Control Flow

This header has no executable flow, but its fields drive the SMU8 implementation. `smu8_smu_init()` allocates `struct smu8_smumgr`, creates the TOC and SMU buffers, and populates `scratch_buffer[]` entries. `smu8_smu_construct_toc()` fills TOC task lists and records important task indices in fields such as `toc_entry_initialize_index`, `toc_entry_power_profiling_index`, `toc_entry_aram`, and `toc_entry_clock_table`. Firmware loading and clock-table transfer later use those saved indices when sending `PPSMC_MSG_ExecuteJob`.

## Dependencies

The header assumes AMDGPU BO types are visible to compilation units that include it. The scratch ids are interpreted by SMU8 firmware schemas and message definitions included by the C file, especially task argument constants and TOC/job-list layouts.

## Integration Points

`struct smu8_smumgr` is stored in `hwmgr->smu_backend` for SMU8 callbacks. It is private to SMU8 code; generic `smumgr.c` interacts only through function pointers. The enum values bridge driver-side scratch allocation with firmware TOC task arguments, so they are central to firmware-load and power-state save/restore integration.

## Risks

- Fixed array sizes mean new firmware or scratch entries require coordinated capacity updates.
- The enum values are part of driver logic, not just labels; changing order can break lookup and translation functions.
- Several TOC index fields are set during construction and later reused by mailbox commands. Uninitialized or stale values would execute the wrong job.
- Buffer entries mix BO ownership and suballocation metadata; only top-level BOs should be freed as BO handles.

## Test/Build Signals

Compile-time validation occurs through `smu8_smumgr.c` field and enum usage. Runtime signals include correct scratch entry population, valid TOC job execution, successful firmware load status, and successful fusion clock-table transfer.
