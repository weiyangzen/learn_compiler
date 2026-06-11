# Research: sources/llvm-project/clang/include/clang/Basic/Thunk.h

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Thunk.h`
- Purpose: models ABI-specific `this` and return adjustments for virtual thunks, constructors, and destructors.
- Important symbols/configuration: `ReturnAdjustment`, `ThisAdjustment`, and `ThunkInfo`; both adjustments carry a non-virtual delta plus ABI-tagged unions for Itanium and Microsoft encodings, with equality/order helpers based on raw memory comparison.
- Dependencies/integration: forward-declares `CXXMethodDecl` and `Type`; intended for vtable layout/codegen layers that need to identify or sort thunk variants.
- Risks/study notes: `memcmp`-based union comparison assumes zero-initialized padding and fixed representation; `ThunkInfo` warns that sorting may need ABI-specific comparators because `Method` is only meaningful for some ABIs.
