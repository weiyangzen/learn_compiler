# Research: sources/linux/drivers/gpu/drm/xe/xe_pat.h

## Purpose
`xe_pat.h` declares the public interface for Xe PAT selection, programming, dumping, and metadata lookup.

## Important APIs/Data Structures
- `struct xe_pat_table_entry` stores a platform-specific PAT register value, the generic coherency mode it represents, and a validity flag for reserved entries.
- `XE_COH_NONE`, `XE_COH_1WAY`, and `XE_COH_2WAY` describe GPU coherency semantics.
- `XE_PAT_INVALID_IDX` marks unavailable cache-level mappings.
- `xe_pat_init_early()`, `xe_pat_init()`, `xe_pat_dump()`, and `xe_pat_dump_sw_config()` are the lifecycle and debug APIs.
- `xe_pat_index_get_coh_mode()`, `xe_pat_index_get_comp_en()`, and `xe_pat_index_get_l3_policy()` expose decoded PAT metadata.
- `XE_L3_POLICY_*` constants name policy encodings used by newer platforms.

## Control Flow
The header has no runtime control flow. It defines the call contract: select PAT data early per device, program per GT later, and query/dump after initialization.

## Dependencies
The header only includes Linux integer types and forward-declares `drm_printer`, `xe_device`, and `xe_gt`, keeping users independent from the large PAT implementation.

## Integration Points
- Device probe code calls early initialization.
- GT init paths call hardware programming.
- Page-table, BO, and memory policy code consume PAT indices and coherency/compression metadata.
- Debug code uses the dump functions.

## Risks
- The generic cache-level and coherency constants must remain consistent with the table population in `xe_pat.c`.
- `valid` distinguishes reserved entries in software dumps but does not by itself prevent a caller from selecting a reserved index.
- `XE_PAT_INVALID_IDX` is `U16_MAX`; callers must not pass it into query helpers.

## Test/Build Signals
- Header build coverage catches signature drift with `xe_pat.c`.
- Runtime smoke comes from successful probe, GT initialization, and VM binds that use cache levels.
