# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v5.0.c

## Purpose

This file defines IPA register descriptors for IPA v5.0 hardware. It captures the major v5 register layout changes, including unified filter/router cache flush and separate endpoint filter and router cache configuration registers.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v5_0`.
- `FLAVOR_0` moves to offset `0x00000000`, and core config/clock/route/shared-memory/QSB descriptors shift relative to v4.
- Defines `FILT_ROUT_CACHE_FLUSH` instead of pre-v5 `FILT_ROUT_HASH_FLUSH`.
- Defines `LOCAL_PKT_PROC_CNTXT`, `IPA_TX_CFG`, idle, qtime timestamp, and timer descriptors in the `0x000004xx` range.
- Resource descriptors cover source/destination groups 01/23/45/67 and `AGGR_FORCE_CLOSE` moves to `0x000006b0`.
- Endpoint stride changes to `0x80` with endpoint descriptors in the `0x00001000` range.
- Defines separate `ENDP_FILTER_CACHE_CFG` and `ENDP_ROUTER_CACHE_CFG`.
- IPA IRQ descriptors move to the `0x0000c000 + 0x1000 * GSI_EE_AP` block.

## Control Flow

- Static descriptors are selected for IPA v5.0 platforms.
- Table code switches to cache-flush and separate filter/router cache descriptors when `ipa->version >= IPA_VERSION_5_0`.
- Endpoint and interrupt code rely on the new strides and offsets.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Uses generic register descriptor macros and structures.

## Integration Points

- Used by IPA v5.0 probe, endpoint setup, resource programming, table/cache setup, and interrupt handling.
- Directly supports the v5 table-management path in `ipa_table.c`.
- Shared memory and TX descriptors integrate with core IPA configuration.

## Risks

- v5.0 is not compatible with pre-v5 hash descriptors; using old descriptors would flush the wrong register or clobber combined hash fields that no longer exist.
- Endpoint stride changed from `0x70` to `0x80`; wrong stride corrupts per-endpoint programming.
- Interrupt offset block changed substantially from v4.9/v4.11.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v5_0`.
- Runtime signals include v5 probe, endpoint programming, cache flush via `FILT_ROUT_CACHE_FLUSH`, and correct IPA IRQ delivery.
- Table reset tests should verify separate filter and router cache config writes.
