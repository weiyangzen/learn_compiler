# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-vtable-checks.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-vtable-checks.cpp`
Purpose: ensure null/vptr sanitizers run before vtable loads, including MS ABI and pointer-authenticated targets. `get_v`, `delete_it`, and `dyncast` check ordering of type checks versus virtual call/delete/dynamic_cast, and ptrauth-specific stripping/authentication before hashing or calls. This is ABI-heavy; the main risk is touching the vtable before validating the object pointer/dynamic type.
