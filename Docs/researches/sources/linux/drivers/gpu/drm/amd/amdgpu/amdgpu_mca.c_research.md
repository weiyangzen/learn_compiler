# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mca.c

## Purpose
`amdgpu_mca.c` implements AMDGPU Machine Check Architecture/RAS support. It queries MCA status registers, registers MCA-related RAS blocks, initializes MCA bank caches, fetches MCA entries from SMU callbacks, logs/dumps entries, parses per-block error counts, caches unconsumed entries, and exposes debugfs controls.

## Important APIs/Data Structures
- `amdgpu_mca_query_*_error_count()` and `amdgpu_mca_query_ras_error_count()` count CE/UE bits from MC status registers and clear them.
- `amdgpu_mca_mp0_ras_sw_init()`, `amdgpu_mca_mp1_ras_sw_init()`, and `amdgpu_mca_mpio_ras_sw_init()` register RAS blocks.
- `amdgpu_mca_init()`, `amdgpu_mca_fini()`, and `amdgpu_mca_reset()` manage caches and update flags.
- `amdgpu_mca_smu_init_funcs()` installs SMU-specific MCA callbacks.
- `amdgpu_mca_smu_log_ras_error()` collects MCA sets, dispatches parsed counts into `ras_err_data`, and handles cache replay.
- Debugfs files include `mca_debug_mode`, `mca_ue_dump`, and `mca_ce_dump`.

## Control Flow
Initialization zeroes UE update state and initializes per-type cache locks/lists. Logging initializes a temporary MCA set, optionally fetches valid entries from SMU, dumps selected entries, dispatches entries into RAS counters using SMU parse callbacks, caches remaining entries, and then attempts dispatch from the persistent cache. UE collection is suppressed after the first interrupt-triggered update until reset/recovery conditions clear the flag.

## Dependencies
The file depends on AMDGPU RAS infrastructure, UMC register field definitions, PCI register access, SMU-supplied `amdgpu_mca_smu_funcs`, Linux list/mutex/debugfs/seq_file helpers, and RAS event logging/statistics helpers.

## Integration Points
RAS initialization calls the SW init functions for MCA sub-blocks. SMU code installs the callback table. RAS query and interrupt paths call `amdgpu_mca_smu_log_ras_error()` to translate raw MCA entries into block-specific CE/DE/UE counts. Debugfs lets developers force debug mode and inspect raw valid entries.

## Risks
The cache array is sized with `AMDGPU_MCA_ERROR_TYPE_DE`, so only UE and CE indexes are represented; callers must not index DE into caches. `amdgpu_mca_bank_set_merge()` ignores add-entry failures. UE update throttling depends on `amdgpu_ras_intr_triggered()` semantics. SMU callbacks may be unsupported, returning `-EOPNOTSUPP`, and callers must distinguish that from real failures.

## Test/Build Signals
Builds should cover debugfs enabled/disabled and UMC register headers. Runtime signals include RAS block registration errors, MCA event logs, debug mode writes, CE/UE dump output, cache behavior across repeated queries, and correct CE/DE/UE statistics for synthetic SMU MCA entries.
