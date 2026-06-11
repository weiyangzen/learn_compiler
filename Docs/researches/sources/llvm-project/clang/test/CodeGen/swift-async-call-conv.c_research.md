# Research: sources/llvm-project/clang/test/CodeGen/swift-async-call-conv.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/swift-async-call-conv.c`
Purpose: checks Swift async calling convention lowering and `musttail` formation. `SWIFTASYNCCALL` functions like `async_branch`, `async_loop`, and `async_mutual_loop*` must tail-call other async functions when the return is direct; `async_not_all_tail` demonstrates only the last call can be `musttail`; `sync_calling_async` and `c_calling_async` show non-async callers do ordinary calls; the C++ `S` methods and `test_coerced` cover method dispatch and coerce-and-expand temporaries. Risk is ABI breakage if tail-call eligibility or `swiftasync` context passing changes.
