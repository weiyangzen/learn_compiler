# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-array-cookies.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-array-cookies.cpp`
Covers MSVC array new/delete cookie rules: no cookie for trivial-dtor arrays, 4-byte cookie for simple non-trivial arrays, larger aligned cookies for aligned classes, and sized delete[] dispatch in `PR23990::S`. Dependencies are the Microsoft allocation/deallocation entry points (`??_U`, `??_V`, custom delete[]); the file’s value is ABI specificity around allocation size, returned pointer bias, and delete pointer rebasing.
