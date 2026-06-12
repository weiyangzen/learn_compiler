# Research: sources/linux/drivers/net/ipa/ipa_mem.c

## Purpose
`ipa_mem.c` validates and manages IPA-local shared memory regions, maps IPA shared memory, maps optional IMEM/SMEM through the IOMMU, initializes canaries, and issues immediate commands that zero and define IPA-local memory used by AP and modem.

## Important APIs/Data Structures
Public functions are `ipa_mem_find()`, `ipa_mem_init()`, `ipa_mem_exit()`, `ipa_mem_config()`, `ipa_mem_deconfig()`, `ipa_mem_setup()`, and `ipa_mem_zero_modem()`. Important constants include `IPA_MEM_CANARY_VAL`, `QCOM_SMEM_HOST_MODEM`, and `SMEM_IPA_FILTER_TABLE`. The code consumes `struct ipa_mem_data` and arrays of `struct ipa_mem`.

## Control Flow
`ipa_mem_init()` validates memory region definitions against IPA version requirements, stores the local memory table in `ipa`, validates filter/route table memory through `ipa_table_mem_valid()`, sets a 64-bit DMA mask, maps the `"ipa-shared"` resource with write-combine semantics, resolves optional SRAM/IMEM address data, maps IMEM if present, and allocates/maps SMEM if requested.

`ipa_mem_config()` reads `SHARED_MEM_SIZE`, reconciles hardware-reported offset/size with the mapped range, verifies regions fit, allocates a coherent zero buffer, writes canaries before configured regions, and validates microcontroller event-ring alignment. `ipa_mem_setup()` uses immediate commands to initialize header memory, zero processing-context and modem regions, and program `LOCAL_PKT_PROC_CNTXT`. `ipa_mem_zero_modem()` re-zeroes modem-owned regions after modem SSR.

## Dependencies
Dependencies include DMA coherent allocation, IOMMU mapping, platform resources, Device Tree SRAM phandles, Qualcomm SMEM APIs, IPA command transactions, IPA register helpers, table-memory validation, and IPA version definitions.

## Integration Points
`ipa_main.c` calls init before command/GSI setup, config while power/registers are active, setup after command endpoint enable, and exit/deconfig during remove. `ipa_qmi.c` advertises IPA memory offsets/sizes to the modem. `ipa_modem.c` calls `ipa_mem_zero_modem()` during modem crash cleanup.

## Risks
Memory region validation is strict but version-dependent; missing required regions or invalid optional regions stop probe. SMEM allocations are persistent across AP lifetime and must match expected size when already present. IMEM/SMEM addresses may not be page-aligned, requiring careful alignment for IOMMU maps. `ipa_mem_valid()` logs missing required regions but currently returns true after that loop, so downstream checks are important.

## Test/Build Signals
Runtime errors identify invalid IDs, duplicates, alignment problems, size overflow, missing resources, DMA mask failures, IOMMU failures, SMEM size mismatches, and canary/ring alignment issues. Successful setup requires command transactions to allocate and complete. Build signals include linkage with SMEM, IOMMU, command, and table APIs.
