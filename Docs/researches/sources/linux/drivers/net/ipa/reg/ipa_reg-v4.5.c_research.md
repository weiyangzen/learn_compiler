# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v4.5.c

## Purpose

This file defines IPA register descriptors for IPA v4.5 hardware. It represents a mid-v4 layout with timestamp/timer registers, expanded resource groups, and pre-v5 endpoint hash configuration.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v4_5`.
- Defines core registers including `COMP_CFG`, `CLKON_CFG`, `ROUTE`, `SHARED_MEM_SIZE`, QSB limits, and `FILT_ROUT_HASH_FLUSH`.
- Defines TX and timing descriptors: `IPA_TX_CFG`, `QTIME_TIMESTAMP_CFG`, `TIMERS_XO_CLK_DIV_CFG`, and `TIMERS_PULSE_GRAN_CFG`.
- Resource group descriptors include source groups 01/23/45 and destination groups 01/23/45.
- Endpoint descriptors use `0x70` stride and include `ENDP_FILTER_ROUTER_HSH_CFG`.
- Interrupt descriptors use the `0x00003000 + 0x1000 * GSI_EE_AP` block.

## Control Flow

- The file statically initializes register descriptors.
- Version selection chooses `ipa_regs_v4_5`; common code uses generic helpers for all accesses.
- Table code clears filter/router hash tuple fields through `ENDP_FILTER_ROUTER_HSH_CFG` on this pre-v5.0 version.

## Dependencies

- Depends on IPA register IDs from `ipa_reg.h`, execution environment IDs from `ipa_version.h`, and Linux bit helpers.
- Uses the generic register descriptor model.

## Integration Points

- Integrated with IPA v4.5 platform data.
- Endpoint, resource, table, interrupt, power, and microcontroller paths consume descriptors by register ID.
- Timing descriptors integrate with timestamp and timer configuration paths.

## Risks

- Resource group coverage differs from v4.7/v4.9 and v5.0, so generic resource code must use platform resource definitions consistently.
- Pre-v5 hash config combines filter and router fields in one endpoint register; table code must preserve unrelated fields.
- Timer/timestamp masks must match hardware or time-based features will behave incorrectly.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v4_5`.
- Runtime signals include successful endpoint configuration, hash flush, timestamp/timer programming, and IPA IRQ handling.
- Data-plane tests should include route/filter hash tuple reset and aggregation behavior.
