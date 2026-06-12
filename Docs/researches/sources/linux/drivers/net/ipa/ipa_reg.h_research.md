# Research: sources/linux/drivers/net/ipa/ipa_reg.h

## Purpose
`ipa_reg.h` is the central register ID and field-ID catalog for IPA hardware. It documents how registers are addressed, parameterized, and field-encoded through shared `reg.h` helpers.

## Important APIs/Data Structures
`enum ipa_reg_id` enumerates global, resource, endpoint, IRQ, timing, route/filter/cache, and shared memory registers. Numerous field enums identify bitfields for each register class, such as `ipa_reg_comp_cfg_field_id`, endpoint init fields, resource group limits, Qtime timer fields, and IRQ IDs. It also defines hardware value enums such as `ipa_cs_offload_en`, `ipa_nat_type`, `ipa_mode`, `ipa_aggr_en`, `ipa_aggr_type`, `ipa_seq_type`, `ipa_seq_rep_type`, and `ipa_pulse_gran`.

The header declares version-specific `struct regs` tables and the APIs `ipa_reg()`, `ipa_reg_init()`, and `ipa_reg_exit()`.

## Control Flow
The header provides no executable flow. Runtime code requests a `struct reg` by `enum ipa_reg_id`, then uses `reg_offset()`, `reg_n_offset()`, `reg_encode()`, `reg_decode()`, and `reg_bit()` with the field IDs defined here.

## Dependencies
It includes `reg.h` and forward-declares `struct ipa` and `struct platform_device`. Register table definitions live in version-specific files outside this work item.

## Integration Points
Endpoint programming, memory setup, resource configuration, interrupt handling, hardware setup, table flushing, and QMI-related memory calculations all use these IDs. The enum order must match version table indexes.

## Risks
Because field IDs are shared with per-version masks, reordering or inserting enum values incorrectly can silently encode wrong bits. Comments note many version constraints; callers must pair these with `ipa_reg_id_valid()` and explicit version checks.

## Test/Build Signals
Compile-time errors catch missing enum names or table declarations. Runtime register warnings come from `ipa_reg()`. Hardware bring-up failures often trace back to wrong register field definitions in this header or version tables.
