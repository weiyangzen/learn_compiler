# Research: sources/linux/drivers/net/ipa/ipa_reg.c

## Purpose
`ipa_reg.c` selects the register definition table for the active IPA version, validates register IDs before use, maps the IPA register MMIO resource, and provides the `ipa_reg()` lookup helper used throughout the driver.

## Important APIs/Data Structures
Public APIs are `ipa_reg()`, `ipa_reg_init()`, and `ipa_reg_exit()`. `ipa_regs()` maps `enum ipa_version` to one of the version-specific `struct regs` tables declared in `ipa_reg.h`. `ipa_reg_id_valid()` encodes per-version register availability.

## Control Flow
During init, `ipa_reg_init()` chooses a version register table, verifies its count does not exceed `IPA_REG_ID_COUNT`, obtains the `"ipa-reg"` platform resource, maps it with `ioremap()`, and stores `ipa->regs`. Callers then use `ipa_reg()` to validate a requested register ID and retrieve its `struct reg`. Exit unmaps the register window.

## Dependencies
The file depends on platform resources, I/O mapping, IPA version values, `struct regs`/`struct reg` helpers from `reg.h`, and version-specific register tables defined elsewhere.

## Integration Points
Nearly every IPA subsystem uses `ipa_reg()` before register reads/writes. `ipa_main.c` calls init before any hardware config and exit after all hardware users are done.

## Risks
The validity table must match each version-specific register table. A false positive can return an undefined register entry; a false negative triggers a warning and NULL. Callers generally assume non-NULL because register use is guarded by version checks elsewhere.

## Test/Build Signals
Build linkage verifies all declared version tables exist. Runtime signals include `"ipa-reg"` resource errors, mapping failures, invalid-version `-EINVAL`, and WARN messages for invalid register IDs.
