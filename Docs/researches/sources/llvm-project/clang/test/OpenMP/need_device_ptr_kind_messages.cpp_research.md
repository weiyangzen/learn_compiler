# Research: sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_messages.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_messages.cpp`
- Purpose: diagnostic test for invalid `need_device_ptr` kind arguments in `declare variant adjust_args`.
- Important symbols/config: `host_entry_a` intentionally uses invalid `foo`, expecting both a specific invalid-kind error and a follow-on clause-parse error; `host_entry_b/c` are valid `fb_nullify` and `fb_preserve` controls.
- Dependencies/integration/risk: OpenMP 6.1-only parser coverage. Useful for validating accepted enumerants and recovery quality around clause parsing.
