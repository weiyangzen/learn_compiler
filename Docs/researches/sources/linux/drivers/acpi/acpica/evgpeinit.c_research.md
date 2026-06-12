# Research: sources/linux/drivers/acpi/acpica/evgpeinit.c

## Purpose
`evgpeinit.c` performs system-level GPE initialization and later GPE namespace updates. It builds the permanent FADT-defined GPE0/GPE1 blocks during subsystem init and, after dynamic table loads, walks relevant namespaces to discover newly available `_Lxx` and `_Exx` control methods and enable the corresponding GPEs.

## Important APIs And Data Structures
- Initialization entry point: `acpi_ev_gpe_initialize()`.
- Dynamic-update hook: `acpi_ev_update_gpes(acpi_owner_id table_owner_id)`.
- GPE discovery support: `acpi_ev_match_gpe_method()` and `struct acpi_gpe_walk_info`.
- Important globals include FADT GPE descriptors, `acpi_gbl_gpe_fadt_blocks[]`, `acpi_gbl_fadt_gpe_device`, the GPE xrupt list head, and current namespace mutex state.

## Control Flow
`acpi_ev_gpe_initialize()` first acquires the namespace mutex and emits init diagnostics. It examines the FADT’s GPE0 and GPE1 block lengths and addresses, remembering that each block length covers both status and enable halves so the effective register count is half the length. If GPE0 exists, it computes the maximum GPE number for that block and calls `acpi_ev_create_gpe_block()` to materialize the permanent ACPICA data structures.

If GPE1 exists, the function checks for overlap with the GPE0 numbering space. Overlap is treated as a firmware error and causes GPE1 to be ignored. Otherwise it creates the second block with the specified base GPE number. If neither block exists, it logs that GPEs are absent and still returns success because GPE hardware is optional in ACPI.

`acpi_ev_update_gpes()` is the post-`Load()` maintenance path. It acquires the event mutex, seeds a `gpe_walk_info` structure with the newly loaded table owner ID, and walks every GPE xrupt descriptor and GPE block currently registered. For each block it invokes `acpi_ns_walk_namespace()` underneath the block’s device node to find `_Lxx/_Exx` methods via `acpi_ev_match_gpe_method()`. Any new matching methods are decoded, connected to GPE descriptors, and immediately enabled. A final info log reports how many new GPEs were enabled.

## Dependencies
- GPE block constructors from `evgpeblk.c`.
- Namespace walking and owner-ID filtering from the namespace subsystem.
- Method-name decoding logic in the broader GPE/event layer.
- FADT table globals and optional logical-address translation macros.

## Integration Points
- Called from `evevent.c` during global event initialization.
- Supports runtime `Load()` and `load_table()` flows by binding newly loaded GPE methods to already existing GPE blocks.
- Feeds the dispatch engine in `evgpe.c` by populating method-node associations and enable state.

## Risks
- The FADT overlap check is critical; a bad overlap decision would either alias two hardware blocks or incorrectly suppress a valid GPE1 range.
- The dynamic update path assumes table owner IDs reliably scope newly loaded namespace content.
- Namespace walking while holding event-state locks must remain carefully ordered to avoid deadlocks with other ACPICA subsystems.
- Treating absence of all FADT GPE blocks as success is correct per spec, but downstream code must not assume GPE infrastructure exists.

## Test/Build Signals
- Initialization logs and explicit overlap/create-failure errors are the primary runtime signals.
- Good tests include FADT tables with only GPE0, only GPE1, overlapping ranges, zero-length blocks, and post-load appearance of new `_Lxx/_Exx` methods.
- Conditional logical-address support under `ACPI_GPE_USE_LOGICAL_ADDRESSES` changes address sourcing and deserves configuration coverage.
