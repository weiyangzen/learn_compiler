# Research: sources/linux/drivers/net/ipa/ipa_table.c

## Purpose

This file implements IPA filter and route table management. It validates table memory regions, allocates host-side coherent table templates, initializes IPA-resident table regions with immediate commands, resets AP or modem-owned entries to the zero rule, and flushes hash/cache state after table updates.

## Important APIs/Data Structures

- `ipa_table_hash_support()` gates hashed table behavior; IPA v4.2 is the explicit no-hash exception.
- `ipa_filtered_valid()` validates the endpoint bitmap against `ipa->filter_count`.
- `ipa_table_setup()`, `ipa_table_config()`, `ipa_table_reset()`, and `ipa_table_hash_flush()` are the operational entry points.
- `ipa_table_init()` and `ipa_table_exit()` own `ipa->table_virt` and `ipa->table_addr`, a DMA-coherent area containing the zero rule, filter bitmap, and repeated zero-rule DMA addresses.
- `ipa_table_mem_valid()` records `ipa->filter_count` or `ipa->route_count` from IPA memory region sizes and enforces hashed/non-hashed layout constraints.
- Internal helpers use `struct ipa_mem`, `struct gsi_trans`, IPA command builders, endpoint ownership (`GSI_EE_AP`/`GSI_EE_MODEM`), and register descriptors from `ipa_reg()`.

## Control Flow

- Early validation runs through `ipa_table_mem_valid()` before allocation; it checks IPv4/IPv6 parity, minimum entries, command field fit, modem/AP route capacity, and hashed table expectations.
- `ipa_table_init()` allocates coherent memory, writes an all-zero rule, writes the hardware filter bitmap, and fills the remaining slots with the zero-rule DMA address.
- `ipa_table_setup()` allocates one transaction and adds IPv4/IPv6 route and filter table-init commands. Filter setup also DMA-zeroes unused filter table space.
- `ipa_table_reset()` calls filter reset and route reset for either modem or AP ownership. Filter reset walks `ipa->filtered` endpoints and issues per-endpoint DMA updates; route reset updates contiguous route ranges.
- `ipa_table_config()` clears hash tuple/cache configuration for AP and modem endpoints/routes.
- `ipa_table_hash_flush()` writes either `FILT_ROUT_HASH_FLUSH` on pre-v5.0 hardware or unified `FILT_ROUT_CACHE_FLUSH` on v5.0+.

## Dependencies

- IPA core state from `ipa.h`, endpoint metadata from `ipa_endpoint.h`, memory layout from `ipa_mem.h`, and version constants from `ipa_version.h`.
- GSI transactions and command builders from `gsi_trans.h` and `ipa_cmd.h`.
- Register descriptors and field helpers from `ipa_reg.h` and `reg.h`.
- Linux DMA, I/O, bit operations, and build-time assertions.

## Integration Points

- Called during IPA probe/startup after memory layout and endpoint data are known.
- Consumed by endpoint and modem lifecycle paths to reset AP-owned or modem-owned filter/route entries.
- Shares table count and address state through `struct ipa`, so the memory validator must run before `ipa_table_init()`.
- Uses IPA immediate commands, so table programming is synchronized through the GSI command channel rather than direct CPU writes to IPA local memory.

## Risks

- A bad memory map can silently point table-init commands at wrong IPA SRAM offsets; the validator is the main defense.
- Version-specific hash/cache behavior changes at IPA v5.0 and v4.2, so wrong version gating would flush or configure nonexistent registers.
- The pre-v5.0 filter bitmap shifts endpoint bits left by one for the global filter slot; using the wrong representation would bind rules to the wrong endpoint.
- Route reset assumes modem routes are contiguous at the start of each table.
- Transaction allocation failures are reported but table reset attempts still continue from filter to route.

## Test/Build Signals

- Compile-time signals include `BUILD_BUG_ON()` checks for 64-bit table slots and zero-rule size.
- Probe-time signals are failures from `ipa_table_mem_valid()`, `ipa_table_init()`, `ipa_table_setup()`, and `ipa_table_hash_flush()`.
- Runtime logs include explicit errors for invalid filter endpoint counts and failed reset transaction allocation.
- Hardware-facing validation should include modem boot, AP/modem reset, hash flush, and IPA versions both before and after v5.0.
