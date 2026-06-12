# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v3.5.1.c

## Purpose

This file defines IPA register descriptors for IPA v3.5.1 hardware. It extends the v3.1-style register map with additional clock, TX, flavor, and idle-indication fields.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v3_5_1`.
- Defines core descriptors for `COMP_CFG`, `CLKON_CFG`, `ROUTE`, `SHARED_MEM_SIZE`, QSB limits, and `FILT_ROUT_HASH_FLUSH`.
- Adds `IPA_TX_CFG`, `FLAVOR_0`, and `IDLE_INDICATION_CFG` descriptors compared with older layouts.
- Resource group descriptors cover source/destination groups 01 and 23.
- Endpoint descriptors cover init config through status plus `ENDP_FILTER_ROUTER_HSH_CFG`.
- IPA IRQ and suspend descriptors use the `0x00003000 + 0x1000 * GSI_EE_AP` interrupt block.

## Control Flow

- Static descriptors are compiled into the driver.
- Version selection chooses `ipa_regs_v3_5_1`; common IPA code then abstracts access through `reg.h` helpers.
- Endpoint and table paths use strided endpoint and hash descriptors for per-endpoint setup and hash tuple clearing.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Shares the generic register model from `reg.h` through included IPA register definitions.

## Integration Points

- Used by IPA v3.5.1 platform data and probe.
- Endpoint setup uses this table for header, mode, aggregation, HOL, deaggregation, resource, sequence, and status programming.
- Table management uses hash flush and endpoint filter/router hash config descriptors.
- Interrupt and microcontroller code use the IPA IRQ descriptors.

## Risks

- v3.5.1 clock and TX fields differ from v3.1, so common configuration must use field IDs that exist in this table.
- Resource group count is smaller than v3.1, so assuming groups 45/67 exist would fail.
- Hash-related descriptors must stay aligned with pre-v5 table semantics.

## Test/Build Signals

- Build signal is successful compilation of `ipa_regs_v3_5_1`.
- Runtime signals include correct flavor detection, TX configuration, endpoint setup, hash flush, and IPA interrupt handling.
- Descriptor warnings or failed endpoint setup indicate mismatched IDs or masks.
