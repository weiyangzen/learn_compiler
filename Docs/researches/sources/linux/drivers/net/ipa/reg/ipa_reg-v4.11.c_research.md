# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v4.11.c

## Purpose

This file defines IPA register descriptors for IPA v4.11 hardware. It is a late-v4 pre-v5 table with expanded compatibility fields and the `0x00004000` IPA interrupt block.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v4_11`.
- Defines a dense `COMP_CFG` mask with QMB, GSI ordering, loop-protection, cache, and atomic fetcher controls.
- Defines full `CLKON_CFG`, route, shared memory, QSB, and `FILT_ROUT_HASH_FLUSH` descriptors.
- Defines TX, flavor, idle, qtime timestamp, XO clock divider, and pulse granularity descriptors.
- Resource descriptors cover source/destination groups 01 and 23.
- Endpoint descriptors include `ENDP_FILTER_ROUTER_HSH_CFG` for pre-v5 combined hash tuple configuration.
- IPA IRQ descriptors use the v4.9/v4.11 `0x00004000 + 0x1000 * GSI_EE_AP` block.

## Control Flow

- Static descriptors are selected by IPA version.
- Common configuration code encodes fields through `reg_encode()` and writes MMIO through descriptor offsets.
- Table code uses the pre-v5 hash flush and combined endpoint hash config descriptors.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit helpers.
- Uses the generic `struct reg` and `struct regs` model.

## Integration Points

- Integrated by v4.11 platform data and probe logic.
- Power/configuration code uses `COMP_CFG` and `CLKON_CFG`.
- Endpoint/resource/table/interrupt code consume their respective descriptors.
- Timing descriptors integrate with timestamp and timer configuration.

## Risks

- The wide `COMP_CFG` mask has many version-specific controls; wrong bit positions can produce subtle bus or ordering bugs.
- v4.11 remains pre-v5 for hash config, so v5 cache descriptors must not be used.
- IRQ offset compatibility with v4.9 must be deliberate, not assumed for adjacent versions.

## Test/Build Signals

- Build signal is successful export of `ipa_regs_v4_11`.
- Runtime signals include successful probe, clocks/configuration, endpoint setup, hash flush, timer programming, and IPA IRQ handling.
- Hardware validation should include suspend/resume and modem restart to exercise IRQ suspend descriptors and table reset paths.
