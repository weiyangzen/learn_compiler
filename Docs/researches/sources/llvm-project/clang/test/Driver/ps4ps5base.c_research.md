# Research: sources/llvm-project/clang/test/Driver/ps4ps5base.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/ps4ps5base.c`
Purpose: ensures PS4/PS5 always compile with `-fno-use-init-array` and reject `-fuse-init-array`. Important checks are unconditional emission of `-fno-use-init-array`, absence of the opposite flag, and target-specific unsupported-option diagnostics. Integration role: locks in a console ABI rule about constructor section format. Risk/study note: small but ABI-critical, since `.init_array` support would affect binary startup conventions.
