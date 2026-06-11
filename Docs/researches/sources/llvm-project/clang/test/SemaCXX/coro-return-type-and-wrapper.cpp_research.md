# Research: sources/llvm-project/clang/test/SemaCXX/coro-return-type-and-wrapper.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coro-return-type-and-wrapper.cpp`
Purpose: enforces that types marked `[[clang::coro_return_type]]` can only be returned from true coroutines or functions explicitly marked `[[clang::coro_wrapper]]`. Important coverage includes alias templates, lambdas, `std::function` call operators, and a mismatched `coroutine_traits<Task, int>` specialization. Integration role is attribute-based semantic enforcement around coroutine wrapper construction; risk is note-heavy instantiation paths inside library-like templates.
