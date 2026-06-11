# Research: sources/llvm-project/clang/test/Index/recursive-cxx-member-calls.cpp

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/recursive-cxx-member-calls.cpp`
Purpose: stress libclang token annotation and source loading on deeply chained C++ member calls inside a realistic-looking attribute parser. Key symbols are `clang::AttributeList::Kind`, `AttributeList::getKind`, `clang::IdentifierInfo::{getNameStart,getLength,getName}`, `llvm::StringRef`, and `llvm::StringSwitch`; `RUN` blocks verify both token-level and AST-level references across templates, constructors, member refs, casts, and a long fluent `.Case(...).Default(...)` chain. Dependencies are local stubs for `std::pair`, `memcmp`, `magic_length`, and miniature LLVM/Clang types; risks/study notes: the test intentionally uses unsafe casts and pointer arithmetic, and it preserves a known FIXME for a missing `llvm` namespace ref, making it useful for studying recursive reference emission rather than correctness of the toy implementation.
