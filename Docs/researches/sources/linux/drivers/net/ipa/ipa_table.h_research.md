# Research: sources/linux/drivers/net/ipa/ipa_table.h

## Purpose

This header declares the IPA filter and route table management interface used by the rest of the IPA driver. It exposes validation, initialization, configuration, reset, hash flush, and teardown hooks without exposing the internal table layout.

## Important APIs/Data Structures

- `ipa_filtered_valid()` checks whether a filter endpoint bitmap is nonempty and fits the configured filter table capacity.
- `ipa_table_hash_support()` reports whether the current IPA version supports hashed table/cache handling.
- `ipa_table_mem_valid()` validates IPA-resident filter or route memory regions and records derived table counts in `struct ipa`.
- `ipa_table_init()`/`ipa_table_exit()` allocate and free the coherent host table template.
- `ipa_table_setup()` programs IPA-resident route/filter table regions.
- `ipa_table_config()` configures hash tuple/cache fields.
- `ipa_table_reset()` resets AP or modem-owned entries.
- `ipa_table_hash_flush()` synchronizes hashed table or cache updates.

## Control Flow

- Consumers first validate memory regions with `ipa_table_mem_valid()` and endpoint masks with `ipa_filtered_valid()`.
- Early setup calls `ipa_table_init()` for host DMA memory, then `ipa_table_setup()` to program IPA SRAM tables.
- Runtime setup calls `ipa_table_config()` and reset paths call `ipa_table_reset(ipa, modem)` based on owner.
- Hash updates are synchronized with `ipa_table_hash_flush()` when the hardware supports them.

## Dependencies

- Forward-declares `struct ipa` and includes only `<linux/types.h>`, keeping compile dependencies narrow.
- The implementation depends on IPA memory, endpoint, command, GSI, and register layers, but callers do not need those implementation details.

## Integration Points

- Used by IPA main/probe code to establish table memory.
- Used by modem/AP lifecycle code to restore route/filter entries to the zero rule.
- Used by version-sensitive code to skip hash table handling on unsupported hardware.

## Risks

- The API assumes callers perform setup in order: memory validation before initialization and setup.
- `ipa_table_reset()` has no return value, so reset failures are logged inside the implementation rather than propagated.
- No teardown complement exists for `ipa_table_setup()` or `ipa_table_config()`, so callers must not expect a symmetric deconfiguration path.

## Test/Build Signals

- Header-level build signal is successful inclusion from IPA source files without circular dependencies.
- Functional signals come from probe success, table reset logs, and hash flush behavior under supported and unsupported IPA versions.
