# Research: sources/llvm-project/clang/test/PCH/coroutines.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/coroutines.cpp`
Purpose: PCH round-trip test for coroutines syntax and dependent coroutine constructs. Important symbols are minimal `std::coroutine_traits` and `coroutine_handle`, `suspend_always`, templates `f`, `f2`, `f3`, overloaded `operator co_await`, and `g()` instantiating some paths. Dependencies/integration: coroutine AST nodes, promise lookup, dependent `co_await`, `co_yield`, and `co_return` serialization. Risk/study note: intentionally minimal runtime model; only syntax/AST correctness matters.
