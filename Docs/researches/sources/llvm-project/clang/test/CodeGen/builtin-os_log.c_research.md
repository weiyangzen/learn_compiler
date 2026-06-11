# Research: sources/llvm-project/clang/test/CodeGen/builtin-os_log.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-os_log.c`
Large Darwin/x86-only CodeGen test for `__builtin_os_log_format_buffer_size` and `__builtin_os_log_format`. It verifies helper-function synthesis, privacy/mask parsing, width/precision arguments, wide strings, invalid specifiers, `%m`, long double packing, and helper merging; risk is high brittleness because helper names and byte-layout checks are tightly coupled to the emitted ABI encoding.
