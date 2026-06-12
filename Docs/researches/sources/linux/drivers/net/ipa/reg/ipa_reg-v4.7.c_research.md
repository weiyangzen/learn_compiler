# Research: sources/linux/drivers/net/ipa/reg/ipa_reg-v4.7.c

## Purpose

This file defines IPA register descriptors for IPA v4.7 hardware. It is a late-v4 pre-v5 register map with hash-flush support and combined endpoint filter/router hash configuration.

## Important APIs/Data Structures

- Exports `const struct regs ipa_regs_v4_7`.
- Defines core config, clock, route, shared memory, QSB, hash flush, aggregation, TX, flavor, idle, timestamp, and timer descriptors.
- Resource group descriptors cover source/destination groups 01 and 23.
- Endpoint descriptors include init config, NAT, header, mode, aggregation, HOL, deaggregation, resource group, sequence, status, and `ENDP_FILTER_ROUTER_HSH_CFG`.
- IPA IRQ descriptors use the `0x00003000 + 0x1000 * GSI_EE_AP` block.

## Control Flow

- Static data is selected at runtime based on detected IPA version.
- Common endpoint code computes per-endpoint offsets from the strided descriptors.
- Table code uses the combined hash config descriptor to zero either filter-related or route-related fields while preserving the other side.

## Dependencies

- Depends on `ipa_reg.h`, `ipa_version.h`, and Linux bit macros.
- Uses the shared register model from `reg.h`.

## Integration Points

- Used by v4.7 IPA platform configuration.
- Endpoint setup, resource programming, table hash/cache configuration, interrupt handling, and timer/timestamp setup all consume this table.
- Pre-v5 table management depends on `FILT_ROUT_HASH_FLUSH`.

## Risks

- v4.7 is similar to v4.9 but not identical; interrupt block and field masks must be selected by exact hardware version.
- Combined filter/router hash config means careless writes can clear fields owned by the other table type.
- Resource group assumptions must align with the platform data for v4.7.

## Test/Build Signals

- Build signal is successful compilation of `ipa_regs_v4_7`.
- Runtime signals include successful probe, endpoint programming, hash flush, and no register-helper warnings.
- Functional tests should cover both AP and modem table reset paths on hash-capable pre-v5 hardware.
