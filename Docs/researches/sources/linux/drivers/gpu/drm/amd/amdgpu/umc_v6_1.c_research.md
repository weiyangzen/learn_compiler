# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v6_1.c

## Purpose
`umc_v6_1.c` implements UMC 6.1 RAS support for Vega20/Arcturus-style memory controllers. It manages CE counters, scans MCA status for CE/UE conditions, converts UE addresses into retired-page records, and exposes RAS hardware operations plus counter initialization.

## Important APIs/Data Structures
- `umc_v6_1_channel_idx_tbl` maps UMC/channel instances to logical memory channel indexes.
- `umc_v6_1_enable_umc_index_mode()`, `disable`, and `get_umc_index_mode_state()` preserve and toggle RSMU UMC index mode around direct register access.
- `get_umc_6_reg_offset()` computes per-channel UMC register offsets.
- `umc_v6_1_query_correctable_error_count()` reads lower/higher chip ECC counters and SRAM CE status.
- `umc_v6_1_querry_uncorrectable_error_count()` classifies UE/deferred/fatal MCA status bits.
- `umc_v6_1_query_error_address()` converts UE MCA addresses to retired physical pages using channel indexing and 8KB/256B address macros.
- `umc_v6_1_ras` exports RAS hardware ops and `err_cnt_init`.

## Control Flow
Count queries preserve current RSMU index-mode state, disable index mode if needed, optionally disallow DF C-state on Arcturus, loop all UMC instances/channels, read CE and UE state, restore DF C-state and index mode, then clear error counters. Address queries follow the same access-protection pattern, loop channels, read `MCUMC_STATUS`, skip empty status, clear status when address collection is disabled, and for valid UECC errors read `MCUMC_ADDRT0`, mask low LSB bits, compose a retired physical page, fill the RAS error record, and clear status.

Counter initialization loops all channels, selects lower and higher chip counters, enables APIC-based CE interrupts, and writes `UMC_V6_1_CE_CNT_INIT`.

## Dependencies
The file depends on AMDGPU RAS/UMC helpers, RSMU index registers, generated UMC 6.1.1 and 6.1.2 register headers, DF C-state control, and `LOOP_UMC_INST_AND_CH`. Register access uses PCI MMIO helpers including 64-bit MCA reads.

## Integration Points
ASIC setup installs `umc_v6_1_ras` for supported UMC 6.1 devices. Generic RAS code invokes the `query_ras_error_count`, `query_ras_error_address`, and `err_cnt_init` callbacks. The channel index table is assigned into `adev->umc.channel_idx_tbl` by surrounding setup code.

## Risks
- Arcturus and non-Arcturus use different register offsets; incorrect `adev->asic_type` handling reads the wrong MCA/counter registers.
- Index-mode state must be restored after queries, including error paths.
- Address conversion is specific to this generation's interleave layout and records one retired page per UE.
- The function name typo `querry` is harmless but can make grep/discovery less reliable.

## Test/Build Signals
- Build signal: generated RSMU and UMC headers must define both Vega20 and Arcturus register names.
- Runtime signal: CE counters should include both lower and higher chip counts and reset after query.
- Address signal: injected UECC with valid address should produce one `amdgpu_umc_fill_error_record()` with the expected logical channel index.
- Power-management signal: Arcturus queries should log warnings if DF C-state transitions fail.
