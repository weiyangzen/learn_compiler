# Research: sources/llvm-project/clang/test/Driver/basic-block-address-map.c

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/basic-block-address-map.c`
- Purpose: target gating for `-fbasic-block-address-map`.
- Key coverage: accepted on x86_64, aarch64, MSVC, and MinGW; removed by `-fno-basic-block-address-map`; rejected on Apple Darwin.
- Dependencies/integration: `%clang -###` and one `not %clang -c` runtime rejection.
- Risks/study notes: support matrix is explicit; backend capability changes will need test updates.
