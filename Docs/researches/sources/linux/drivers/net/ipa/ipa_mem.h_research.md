# Research: sources/linux/drivers/net/ipa/ipa_mem.h

## Purpose
`ipa_mem.h` defines the IPA-local memory region model and the memory-management API used by setup, QMI, table, and modem recovery paths.

## Important APIs/Data Structures
`enum ipa_mem_id` enumerates IPA-local memory regions for microcontroller shared/info space, IPv4/IPv6 filter and route tables, modem/AP headers, processing contexts, modem memory, statistics, NAT, and an end marker. `struct ipa_mem` describes each region by ID, offset, size, and canary count. `IPA_MEM_MAX` caps any region zeroing operation to two pages.

Exported functions include `ipa_mem_find()`, `ipa_mem_init()`, `ipa_mem_exit()`, `ipa_mem_config()`, `ipa_mem_deconfig()`, `ipa_mem_setup()`, and `ipa_mem_zero_modem()`.

## Control Flow
The header documents that region offsets are relative to the `"ipa-shared"` range, canaries precede region bases, offsets must account for canaries, and most alignment is 8-byte based. The intended lifecycle is static region validation/mapping in init, power-active register/DMA setup in config, immediate-command initialization in setup, and modem-only re-zeroing after SSR.

## Dependencies
The header depends only on Linux types and forward-declares `struct ipa`, `struct platform_device`, and `struct ipa_mem_data`. Implementations depend on IPA command, table, register, SMEM, IOMMU, and DMA APIs.

## Integration Points
`ipa_main.c` manages lifecycle. `ipa_qmi.c` reads memory regions to construct modem initialization messages. `ipa_modem.c` uses modem zeroing during crash cleanup. IPA data files provide the `struct ipa_mem_data` consumed by this contract.

## Risks
Region IDs are hardware/version-specific. Optional regions may be absent, so users must handle NULL from `ipa_mem_find()` unless a region is guaranteed required. Sizes in `struct ipa_mem` do not include canary bytes.

## Test/Build Signals
Compile-time type checking catches callers that misuse opaque platform data. Runtime validation in `ipa_mem.c` is the main signal for bad memory layouts, missing required regions, and resource mapping failures.
