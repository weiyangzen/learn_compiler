# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v5.5.c

## Purpose

This file defines IPA register descriptors for IPA v5.5 hardware. It follows the v5 register model while updating core register offsets and selected field masks for the v5.5 layout.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v5_5`.
- Core descriptors include `FLAVOR_0`, `COMP_CFG`, `CLKON_CFG`, `ROUTE`, `SHARED_MEM_SIZE`, and QSB limits with v5.5 offsets.
- Uses `FILT_ROUT_CACHE_FLUSH` for unified route/filter cache flush.
- Defines local packet processor, TX, idle, qtime timestamp, and timer descriptors.
- Resource descriptors cover source/destination groups 01/23/45/67, and `AGGR_FORCE_CLOSE` remains at `0x000006b0`.
- Endpoint descriptors use v5 `0x80` stride and separate `ENDP_FILTER_CACHE_CFG` and `ENDP_ROUTER_CACHE_CFG`.
- IPA IRQ descriptors use the v5 `0x0000c000 + 0x1000 * GSI_EE_AP` block.

## Control Flow

- Static descriptor data is selected by IPA version.
- Common IPA code uses this table through generic register helpers for all MMIO.
- Table code uses v5 cache-flush and separate cache-config descriptors for filter and route entries.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Uses shared `REG*` macros and `struct regs`.

## Integration Points

- Integrated by IPA v5.5 platform data.
- Endpoint, resource, table/cache, interrupt, power, and timing code all consume descriptors from this table.
- The qtime timestamp descriptor omits older DPL timestamp fields, matching v5.5 hardware behavior.

## Risks

- v5.5 offsets differ from v5.0 for core registers; treating v5.5 as v5.0 would break early configuration.
- Field omissions, such as qtime DPL timestamp bits, must align with common code expectations.
- Separate filter/router cache descriptors must be used instead of pre-v5 combined hash configuration.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v5_5`.
- Runtime signals include successful v5.5 probe, cache flush, endpoint setup, and interrupt handling.
- Version-boundary tests should compare v5.0 and v5.5 platforms to catch offset drift.
