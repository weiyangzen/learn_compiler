# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v3.1.c

## Purpose

This file defines IPA register descriptors for IPA v3.1 hardware. It provides the version-specific offsets, strides, and field masks consumed by common IPA code.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v3_1`.
- Defines core configuration registers such as `COMP_CFG`, `CLKON_CFG`, `ROUTE`, `SHARED_MEM_SIZE`, QSB read/write limits, and `FILT_ROUT_HASH_FLUSH`.
- Defines aggregation and local packet processor descriptors including `STATE_AGGR_ACTIVE`, `IPA_BCR`, `LOCAL_PKT_PROC_CNTXT`, `AGGR_FORCE_CLOSE`, and `COUNTER_CFG`.
- Defines source/destination resource group descriptors for groups 01/23/45/67.
- Defines endpoint descriptors for init config, NAT, header, mode, aggregation, HOL block, deaggregation, resource group, sequence, status, and `ENDP_FILTER_ROUTER_HSH_CFG`.
- Defines IPA interrupt status, enable, clear, microcontroller interrupt, and suspend-info/enable/clear descriptors.

## Control Flow

- Static initialization builds the descriptor array.
- IPA runtime code selects `ipa_regs_v3_1` and uses generic register helpers for MMIO.
- Endpoint code uses strided endpoint descriptors to program per-endpoint behavior.
- Table code uses `FILT_ROUT_HASH_FLUSH` and `ENDP_FILTER_ROUTER_HSH_CFG` for hashed table handling.

## Dependencies

- Depends on `ipa_reg.h` for IPA register and field IDs.
- Depends on `ipa_version.h` for `GSI_EE_AP` in interrupt offsets.
- Uses `reg.h` indirectly through IPA register headers and Linux bit helpers.

## Integration Points

- Used by IPA probe/configuration on v3.1 platforms.
- Endpoint, resource, table, interrupt, and microcontroller code all fetch descriptors from this table.
- Interrupt descriptors integrate with AP-owned IPA IRQ handling.

## Risks

- v3.1 resource group masks are wider than later split layouts; wrong masks can corrupt resource limits.
- Endpoint stride is `0x70`, so per-endpoint offset mistakes affect all endpoint configuration.
- Hash flush support is present here; table code assumes the descriptor exists when hash support is true.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v3_1`.
- Runtime signals include successful IPA probe, endpoint setup, resource programming, table hash flush, and IRQ handling.
- Register-helper warnings indicate enum/table mismatch.
