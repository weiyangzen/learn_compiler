# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v4.9.c

## Purpose

This file defines IPA register descriptors for IPA v4.9 hardware. It uses the late-v4 register layout with the IPA interrupt block moved to `0x00004000 + 0x1000 * GSI_EE_AP`.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v4_9`.
- Defines core descriptors for configuration, clocks, route, shared memory, QSB limits, and `FILT_ROUT_HASH_FLUSH`.
- Defines aggregation, TX, flavor, idle, timestamp, and timer descriptors.
- Resource descriptors cover source/destination groups 01 and 23.
- Endpoint descriptors include status and `ENDP_FILTER_ROUTER_HSH_CFG` with pre-v5 combined filter/router hash fields.
- IPA IRQ descriptors use `0x00004008`, `0x0000400c`, `0x00004010`, and `0x0000401c` offset bases plus the AP EE offset.

## Control Flow

- This file contributes static descriptors only.
- IPA version selection picks this table, then common code fetches descriptors by ID and computes offsets or masks.
- Table code uses `FILT_ROUT_HASH_FLUSH` and endpoint hash config descriptors for hash synchronization and tuple clearing.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Uses generic descriptor macros.

## Integration Points

- Used by IPA v4.9 probe and configuration.
- Endpoint code relies on the `0x70` endpoint stride.
- Interrupt handling must use this table because the interrupt block differs from v4.7 and earlier v4 hardware.
- Table setup/reset paths use hash descriptors because v4.9 supports hashed tables.

## Risks

- Accidentally using v4.7 interrupt offsets would mis-handle IPA IRQs even if most endpoint descriptors appear similar.
- Combined hash config requires read-modify-write preservation of unrelated filter/router fields.
- Field masks for TX and timer configuration must match the late-v4 hardware layout.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v4_9`.
- Runtime signals include working IPA IRQ delivery, endpoint setup, table hash flush, and timer/timestamp configuration.
- Data transfer and modem boot tests are useful end-to-end checks for descriptor correctness.
