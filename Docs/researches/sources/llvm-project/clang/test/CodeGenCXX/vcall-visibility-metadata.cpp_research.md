# Research: sources/llvm-project/clang/test/CodeGenCXX/vcall-visibility-metadata.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vcall-visibility-metadata.cpp`
Purpose: validate `!vcall_visibility` metadata on vtables under whole-program-vtables/LTO, including anonymous namespaces, hidden/default visibility, inheritance, and `[[clang::lto_visibility_public]]`. Classes `A`-`G` drive TU-local (`2`), DSO-local (`1`), or absent metadata, plus ThinLTO summary entries. Risk is incorrect visibility classification reducing optimization opportunities or breaking whole-program-vtable assumptions.
