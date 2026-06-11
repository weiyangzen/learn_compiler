# Research: sources/llvm-project/clang/test/CodeGenCXX/builtin-atomic-compare_exchange.cpp

Source group: `group-005781-cd8444ecdb84`
Grouped report: `Docs/researches/groups/group-005781-cd8444ecdb84_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/builtin-atomic-compare_exchange.cpp`
Regression test for `__c11_atomic_compare_exchange_strong` on small aggregate atomics with awkward sizes `S<3>`, `S<4>`, and `S<6>`. The generated IR shows when Clang pads into aligned temporaries (`{S,[1 x i8]}` or `{S,[2 x i8]}`), issues `cmpxchg` on widened integer types (`i32`/`i64`), and copies the old value back into `expected` on failure. This file integrates C11 atomics with C++ aggregate ABI lowering; study note is the size/alignment threshold where direct loads suffice (`S<4>`) versus staging buffers are required.
