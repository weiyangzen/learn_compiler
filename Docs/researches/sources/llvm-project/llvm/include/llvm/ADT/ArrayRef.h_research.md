# Research: sources/llvm-project/llvm/include/llvm/ADT/ArrayRef.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ArrayRef.h`
Purpose: non-owning contiguous slice types for immutable and mutable arrays, heavily used across LLVM APIs to avoid template/container coupling.

Important symbols/configuration:
- `ArrayRef<T>` stores `const T *Data` and `size_t Length`.
- `MutableArrayRef<T>` derives from `ArrayRef<T>` and re-exposes mutable access.
- Constructors accept single elements, pointer+length, ranges, arrays, `SmallVector`, `std::vector`, `std::array`, and initializer lists.
- Provides slice/drop/take helpers, equality/ordering, conversion to `std::vector`, hashing, and `DenseMapInfo`.

Dependencies:
- Depends on `Hashing`, `STLExtras`, `SmallVector`, `xxhash`, plus standard container headers.

Integration role:
- One of LLVM’s core API surface types; used to pass contiguous data cheaply without ownership transfer.
- `APInt` and `APFloat` use it for word arrays and conversion buffers.

Risks:
- Lifetime is entirely external; storing `ArrayRef` beyond source container lifetime is unsafe.
- Initializer-list constructor is especially easy to misuse because it does not extend lifetime.
- `MutableArrayRef` inherits from `ArrayRef`; conversions are convenient but can obscure mutability expectations.

Study notes:
- This type is intentionally trivial and passed by value.
- The deleted assignment-from-temporary overloads are a defensive design against accidental dangling refs.
- If a function needs ownership, `ArrayRef` is the wrong abstraction.
