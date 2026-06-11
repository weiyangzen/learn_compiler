# Research: sources/llvm-project/llvm/include/llvm/Support/Atomic.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Atomic.h`
Legacy declaration header for `llvm::sys::MemoryFence` and `CompareAndSwap`, with platform-specific `cas_flag`. It depends on `Compiler.h` and `DataTypes.h` and exists mainly for older code or platform shims. Study note: the banner explicitly says not to use this in new code; `std::atomic` is the intended replacement.
