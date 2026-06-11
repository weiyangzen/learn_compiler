# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_types.h

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/ittnotify_types.h`
- Purpose: bundled Intel ITT type declarations, mainly group/category IDs.
- Important symbols: `__itt_group_id`, `__itt_group_list`, and the `ITT_GROUP_LIST` macro for generating name tables.
- Integration role: shared type layer used by `ittnotify_config.h` and the profiling runtime.
- Risks: enum values are bitmask ABI constants; accidental edits would break interoperability with external ITT consumers.
- Study notes: small file, mostly static definitions; useful only insofar as profiling APIs classify features by group.
