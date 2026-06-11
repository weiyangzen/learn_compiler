# Research: sources/llvm-project/clang/test/CodeGenCXX/catch-nullptr-and-nonzero-offset-in-offsetof-idiom.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/catch-nullptr-and-nonzero-offset-in-offsetof-idiom.cpp`
- Purpose: regression that null-member-address `offsetof` idioms fold to constants and do not trip pointer-overflow instrumentation.
- Key pieces: `S`, `T`, `Empty`, several `get_offset_*` variants using `nullptr`, integer zero, `void*`, `std::nullptr_t`, constexpr-null pointer, and `__builtin_offsetof`.
- Integration / risks / study notes: validates special handling for common offset idioms, nested member access, and `[[no_unique_address]]` zero-storage members; hard-coded offsets reflect visible layout only.
