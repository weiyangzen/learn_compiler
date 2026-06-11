# Research: sources/llvm-project/clang/test/Index/coroutines.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/coroutines.cpp`
Purpose: source-load regression for coroutine AST exposure under C++20 using `std-coroutine.h` and a custom `std::coroutine_traits<void>` specialization. Study note: it only checks `UnexposedStmt` ranges around `co_return`, so it is guarding cursor stability for coroutine syntax rather than rich semantic naming.
