# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_umc.h

## Purpose
`ras_umc.h` declares the generic UMC RAS interface, memory partition types, address structures, versioned UMC callbacks, bad-page storage state, and public bad-page management APIs.

## Important APIs/Data Structures
Important definitions include VRAM type constants, `UMC_ECC_NEW_DETECTED_TAG`, `UMC_INV_MEM_PFN`, `enum umc_memory_partition_mode`, `umc_flip_bits`, `umc_mca_addr`, `umc_phy_addr`, `umc_bank_addr`, `ras_umc_ip_func`, `eeprom_store_record`, `ras_umc_err_data`, and `ras_umc`. Public functions cover init/fini, address conversion, bad-page handling, logging, loading, cleaning, record queries, and SOC PA/bank translation.

## Control Flow
The header defines callback dispatch points. Runtime flow is generic UMC code selecting a `ras_umc_ip_func`, then calling version-specific conversion methods for bank-to-record, record-to-current-NPS, row-page expansion, and PA/bank translation.

## Dependencies
It includes `ras.h`, `ras_eeprom.h`, and `ras_cmd.h`, and forward-declares `ras_core_context` and `ras_bank_ecc`.

## Integration Points
`ras_umc.c` implements the generic behavior, `ras_umc_v12_0.c` provides concrete callbacks, EEPROM modules share `eeprom_umc_record`, and core/NBIO/PSP modules provide NPS and address translation services.

## Risks
The callback table must be complete for any selected UMC IP. Runtime bad-page arrays grow manually and are protected by mutexes. NPS conversion behavior depends on current partition mode and VRAM type.

## Test/Build Signals
Build should validate all declared APIs have definitions where expected. Tests should mock `ras_umc_ip_func` callbacks and verify generic code handles errors, duplicates, and memory allocation failures.
