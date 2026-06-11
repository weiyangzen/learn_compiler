# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfields.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-bitfields.cpp`
Purpose: verify UBSan load checks for invalid enum values stored in bitfields, while avoiding false positives for C++ `bool` bitfields. `load(S*)` must mask to 10 bits and call `__ubsan_handle_load_invalid_value` if outside enum range; `load_cpp_bool(Bool*)` must not. Integration role is sanitizer selectivity around packed fields.
