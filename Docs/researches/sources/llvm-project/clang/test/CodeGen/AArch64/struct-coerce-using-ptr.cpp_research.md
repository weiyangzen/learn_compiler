# Research: sources/llvm-project/clang/test/CodeGen/AArch64/struct-coerce-using-ptr.cpp

Source group: `group-005121-adf280401d12`
Grouped report: `Docs/researches/groups/group-005121-adf280401d12_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/struct-coerce-using-ptr.cpp`
Purpose: broad ABI regression suite for how Clang coerces C++ aggregates/unions passed by value on AArch64 and arm64_32, especially pointer-heavy layouts.

Important symbols/configuration: two triples are tested: `aarch64-none-elf` and `arm64_32-apple-ios7.0`. The file defines many small structs/unions with pointers, references, arrays, flexible-array tails, packing/alignment attributes, inheritance, empty subobjects, and non-default address spaces. `CHECK-A64` and `CHECK-A64_32` compare direct coercion, indirect passing, truncation/extension, `memcpy` fallback, and metadata like `!nonnull` / `!align`.

Dependencies/integration role: depends on Clang’s AArch64 C++ ABI lowering and aggregate classification. This is effectively a catalogue of borderline layout cases where the frontend must decide between register coercion, integer containers, pointer containers, or indirect-by-address passing.

Risks: very sensitive to ABI rules and data layout differences between LP64 and ILP32-like arm64_32. The address-space cases are especially fragile because they force pointer-to-int and int-to-pointer coercions while preserving addrspace in loads/stores.

Study notes: good anchors are `Sp`/`Spp`/`Sppp` for size-threshold transitions, packed/aligned variants for alignment effects, and `Spaddrspace`/`Sraddrspace` for non-default address-space handling. `dead_on_return` and `memcpy` are useful signals for indirect or expanded passing.
