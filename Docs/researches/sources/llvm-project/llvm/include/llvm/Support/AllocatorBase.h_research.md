# Research: sources/llvm-project/llvm/include/llvm/Support/AllocatorBase.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/AllocatorBase.h`
Defines the LLVM allocator concept via CRTP `AllocatorBase`, the default `MallocAllocator`, and `detail::AllocatorHolder` for value/reference allocator storage. It is the abstraction layer beneath `BumpPtrAllocator` and similar components, depending on `MemAlloc.h` and type traits. Study note: Clang-only static assertions catch derived allocators that forget to implement the core `Allocate/Deallocate` overloads.
