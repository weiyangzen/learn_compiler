# Research: sources/linux/drivers/ras/amd/atl/umc.c

## Purpose
`umc.c` provides UMC topology and address-preparation helpers for ATL. It handles normal UMC MCA address conversion, special MI300 DRAM-address-to-normalized-address reconstruction, MI300 DRAM row retirement, and the top-level UMC MCA address to system physical address conversion path.

## Important APIs/Data Structures
- Public APIs: `int get_umc_info_mi300(void)`, `void amd_retire_dram_row(struct atl_err *a_err)`, and `unsigned long convert_umc_mca_addr_to_sys_addr(struct atl_err *err)`.
- MI300 lookup data: `umc_coh_st_map[]` maps UMC instance identifiers to coherent-station instance IDs.
- MI300 decode state: `addr_hash` stores bank/PC XOR controls, and `bit_shifts` stores normalized-address bit placement derived from SMN registers.
- Address fields: `MI300_UMC_MCA_BANK`, `MI300_UMC_MCA_ROW`, `MI300_UMC_MCA_PC`, `MI300_UMC_MCA_SID`, and related column/row masks from ATL internals.

## Control Flow
`get_umc_info_mi300()` reads MI300 UMC SMN registers from node 0 UMC 0 and caches hash controls and bit shifts, relying on fixed hardware programming across UMC instances. `convert_umc_mca_addr_to_sys_addr()` derives socket ID, die ID, coherent-station instance ID, and normalized address. It first attempts PRM translation through `prm_umc_norm_to_sys_addr()`; if that fails and the system is not PRM-only, it falls back to `norm_to_sys_addr()`.

For MI300, `convert_dram_to_norm_addr_mi300()` extracts DRAM column/bank/row/PC/SID fields from MCA_ADDR, reverses bank and PC hashing, and reconstructs normalized address bits using cached shifts. `amd_retire_dram_row()` dispatches to `retire_row_mi300()`, which enumerates column permutations and toggles row bit 13 so each affected physical page can be translated and passed to `memory_failure()`.

## Dependencies
This file depends on ATL internals, `df_cfg` from `system.c`, AMD SMN reads, x86 CPU topology helpers, PRM translation, software normalized-to-system translation, Linux memory failure/offline APIs, and page poison checks.

## Integration Points
`ras.c` exposes `amd_convert_umc_mca_addr_to_sys_addr()` as a generic RAS hook once ATL registers this converter elsewhere. `fmpm.c` uses both conversion and row-retirement paths to persist and retire memory poison on MI300 systems.

## Risks
MI300 reconstruction depends on register-derived shifts and hash masks being initialized before any translation. The UMC-to-coherent-station table warns on unknown instance IDs but still returns the out-of-range index value. Row retirement loops over many column permutations and intentionally skips invalid or already poisoned pages; translation failures leave pages unretired.

## Test/Build Signals
Build requires ATL internals, AMD SMN access, x86 topology, and memory failure APIs. Runtime signals include MI300 SMN read failures during system info setup, debug prints of reconstructed addresses and UMC topology, and observable page HWPoison/soft failure results after row-retirement requests.
