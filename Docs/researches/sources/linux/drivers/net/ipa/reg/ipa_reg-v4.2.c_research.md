# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v4.2.c

## Purpose

This file defines IPA register descriptors for IPA v4.2 hardware. It is notable because IPA v4.2 does not support hashed tables in the table-management code, even though this register map includes hash enable/flush descriptors.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v4_2`.
- Defines core configuration, clock, route, shared memory, QSB, `FILT_ROUT_HASH_EN`, and `FILT_ROUT_HASH_FLUSH` descriptors.
- Defines `STATE_AGGR_ACTIVE`, `IPA_BCR`, `LOCAL_PKT_PROC_CNTXT`, `AGGR_FORCE_CLOSE`, `COUNTER_CFG`, `IPA_TX_CFG`, `FLAVOR_0`, and `IDLE_INDICATION_CFG`.
- Resource descriptors cover source/destination groups 01 and 23.
- Endpoint descriptors cover init config, NAT, header, mode, aggregation, HOL, deaggregation, resource, sequence, and status.
- Does not define `ENDP_FILTER_ROUTER_HSH_CFG` in the final descriptor list.

## Control Flow

- Provides static descriptors only.
- Common IPA code selects `ipa_regs_v4_2` for v4.2 hardware.
- Table code separately gates hash behavior through `ipa_table_hash_support()`, which returns false for v4.2.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Uses generic `REG*` descriptor macros.

## Integration Points

- Used by IPA probe and configuration for v4.2 platforms.
- Endpoint, resource, interrupt, and microcontroller code use the descriptors through `ipa_reg()`.
- Table code must respect the v4.2 no-hash policy despite hash-related core register descriptors.

## Risks

- The presence of hash enable/flush descriptors can mislead maintainers; the higher-level v4.2 no-hash gate is still required.
- Missing endpoint hash config descriptor means code that unconditionally clears hash tuples would access a null descriptor.
- v4.2 uses the older endpoint stride and interrupt block; wrong version selection can break endpoint and IRQ access.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v4_2`.
- Runtime signals include successful probe and endpoint setup with hashed table paths skipped.
- Regression tests should verify `ipa_table_hash_support()` behavior on v4.2 specifically.
