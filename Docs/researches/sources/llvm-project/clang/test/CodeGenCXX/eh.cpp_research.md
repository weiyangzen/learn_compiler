# Research: sources/llvm-project/clang/test/CodeGenCXX/eh.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/eh.cpp`

- Purpose: broad Itanium EH regression suite covering throw construction, rethrow, catch dispatch, function-try-blocks, `__cxa_end_catch` throwing behavior, catch-by-reference adjustments, goto/switch interactions, and conditional throw expressions.
- Important symbols/config: numerous namespaces `test1`..`test17`; checks on `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_rethrow`, `__cxa_begin_catch`, `__cxa_end_catch`, terminate paths, and Darwin alignment differences.
- Dependencies/integration: integrates Clang EH AST lowering with ABI runtime entry points and cleanup generation under C++11 and `-fassume-nothrow-exception-dtor`.
- Risks/study notes: this is a dense map of EH corner cases. Best study slices are: catch object lifetime/order, function-try-block rethrow rules, and when `__cxa_end_catch` must itself be invoked with unwind edges.
