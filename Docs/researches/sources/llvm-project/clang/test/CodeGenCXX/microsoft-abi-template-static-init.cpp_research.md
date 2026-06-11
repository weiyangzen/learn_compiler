# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-template-static-init.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-template-static-init.cpp`
Purpose: verifies which template/static data definitions are preserved in `@llvm.used` so MSVC-style initialization/linker behavior is honored for exported, selectany, explicit/implicit instantiations, unnamed-namespace statics, and C++17 inline variables. Important symbols are `ExportedTemplate<T>::s`, `selectany_init::{x,x1}`, `A<T>::x`, `X_::ioo`, `X<int>::ioo`, `S1::aoo`, `zoo`, `boo`, and `exported_inline`. Integration role: ensures codegen keeps the right globals alive for initialization even when references are weak or implicit; risk is silent dropping of required dynamic initializers, and study should compare cases that land in `@llvm.used` with the unnamed-namespace comment explaining why some do not.
