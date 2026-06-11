# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/MachO.def

Source group: `group-006166-c6251072b0b9`
Grouped report: `Docs/researches/groups/group-006166-c6251072b0b9_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/MachO.def`
Purpose: X-macro database for Mach-O load commands, load-command struct variants, and Apple platform IDs.

Important symbols/configuration: `HANDLE_LOAD_COMMAND(...)` table for `LC_*` values, `LOAD_COMMAND_STRUCT(...)` list, and `PLATFORM(...)` entries carrying multiple string/target spellings.

Dependencies: macro-driven inclusion by `MachO.h`; no standalone API.

Integration role: lets one canonical table generate enums, unions, and platform mappings in different contexts without duplicating the data.

Risks: because the same file is reused under different macro contracts, any row changes affect multiple generated surfaces at once.

Study notes: this is a classic data-only include file. The platform rows are richer than the load-command rows because they encode naming across several Apple toolchain domains.
