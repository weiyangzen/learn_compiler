# Research: sources/linux/drivers/net/ipa/reg/gsi_reg-v5.0.c

## Purpose

This file defines GSI register descriptors for IPA v5.0/GSI v3.0 hardware. It captures the v5 register-space relocation, wider channel protocol fields, new hardware parameter register, and updated interrupt layout.

## Important APIs/Data Structures

- Exports `const struct regs gsi_regs_v5_0`.
- Channel context descriptors live under the `0x00014000 + 0x12000 * GSI_EE_AP` block.
- Event context descriptors live under the `0x0001c000 + 0x12000 * GSI_EE_AP` block.
- Doorbells move to `0x00024000`/`0x00024800`-style offsets, and command/status/interrupt registers move to the `0x00025000` block.
- `CH_C_CNTXT_0` and `EV_CH_E_CNTXT_0` use wider protocol/type and channel ID fields.
- `HW_PARAM_4` adds event-per-EE and IRAM protocol count fields.

## Control Flow

- The file only initializes static descriptors.
- GSI code selects `gsi_regs_v5_0` for v5.0 hardware and uses descriptor helpers for all MMIO.
- Common code relies on the table to abstract the large offset and field-layout changes from earlier versions.

## Dependencies

- Depends on `gsi_reg.h` for IDs, `ipa_version.h` for `GSI_EE_AP`, and `reg.h` for descriptor types/macros.
- Uses Linux bit helper macros.

## Integration Points

- Version selection chooses this table for IPA v5.0 and compatible GSI v3.0 devices.
- Channel and event-ring lifecycle code depends on the v5 context offsets and wider ID fields.
- Hardware capability discovery can use both `HW_PARAM_2` and `HW_PARAM_4`.
- Interrupt handling depends on the reordered v5 context source registers.

## Risks

- v5.0 is a major register layout break; using late-v4 descriptors would target the wrong address ranges.
- Wider fields must match common code expectations for channel IDs and ring sizes.
- Interrupt source order differs from older tables, so wrong descriptors can mask or clear the wrong source.

## Test/Build Signals

- Build signal is successful compilation and export of `gsi_regs_v5_0`.
- Runtime signals include successful v5.0 probe, capability reads, GSI channel/event-ring setup, and interrupt delivery.
- Data transfer tests should verify doorbells and event rings because their offsets moved substantially.
