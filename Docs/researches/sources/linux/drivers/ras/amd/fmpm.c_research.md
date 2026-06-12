# Research: sources/linux/drivers/ras/amd/fmpm.c

## Purpose
`fmpm.c` implements the AMD FRU Memory Poison Manager. It records memory poison descriptors per field-replaceable unit, stores them persistently as CPER records through ACPI ERST, retires affected MI300 DRAM rows on boot and new machine-check events, and exposes the cached records through RAS debugfs.

## Important APIs/Data Structures
- CPER-private structures: `struct cper_sec_fru_mem_poison`, `struct cper_fru_poison_desc`, and `struct fru_rec`.
- Global caches: `fru_records` holds per-FRU CPER records; `spa_entries` caches translated system physical addresses for debug display.
- Module parameter: `max_nr_entries` controls descriptor capacity per FRU, defaulting to 8 and capped by the `u8` descriptor model.
- Notifier: `fru_mem_poison_nb` hooks the x86 MCE decode chain at `MCE_PRIO_LOWEST`.
- Debugfs sequence file: `fmpm_fops` exposes `ras/fmpm/entries`.

## Control Flow
Module initialization checks AMD Family 19h, ERST availability, MI300A model range, PPIN support, and package count. It allocates one padded record per FRU, initializes CPER fields from CPU CPUID and PPIN, restores matching saved ERST records, writes new or expanded records back to storage, creates debugfs entries, retires previously stored memory rows, and registers the MCE notifier.

On a memory-error MCE, `fru_handle_mem_poison()` retires the DRAM row using ATL, finds the FRU record by PPIN, and calls `update_fru_record()`. Updates are serialized by `fmpm_update_mutex`, duplicate physical rows are ignored using `MASK_ADDR()`, new descriptors are copied into the record, system physical addresses are cached, validation bits are set, checksums are recomputed, and ERST storage is updated.

## Dependencies
This file depends on x86 MCE, PPIN/topology helpers, AMD ATL conversion and row retirement, ACPI APEI ERST, CPER structures, Linux RAS debugfs, CPU hotplug read locking, and memory-failure infrastructure.

## Integration Points
`umc.c` provides `amd_convert_umc_mca_addr_to_sys_addr()` and `amd_retire_dram_row()`. `debugfs.c` supplies the RAS debugfs root. The MCE decode chain supplies live memory poison events, while ERST supplies persistence across boots.

## Risks
The implementation is intentionally MI300-focused and assumes CPU package equals FRU, one FMP section per CPER, x86 MCA reporting, and ERST storage semantics. Initialization fails if saved records contain more entries than the current `max_nr_entries`, or if newly created records cannot all be written. Persistent-storage writes can fail with `-ENOSPC`. Duplicate detection masks row bit 13 and column bits, which is correct for MI300 row retirement but not necessarily for other platforms.

## Test/Build Signals
Build requires `CONFIG_AMD_ATL`, x86 MCE, APEI/ERST, CPER, and debugfs headers. Runtime signals include `FRU Memory Poison Manager initialized`, warnings for storage failures or capacity exhaustion, debugfs output under `ras/fmpm/entries`, and row-retirement effects after injected or real memory MCEs.
