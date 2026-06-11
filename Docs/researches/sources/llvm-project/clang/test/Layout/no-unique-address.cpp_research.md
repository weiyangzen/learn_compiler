# Research: sources/llvm-project/clang/test/Layout/no-unique-address.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/no-unique-address.cpp`
Purpose: standard C++20 `[[no_unique_address]]` coverage for non-MS layout on `x86_64-linux-gnu`, contrasting with the MS-specific companion test. Important namespaces are `Empty`, `POD`, `NonPOD`, `NVSizeGreaterThanDSize`, and `RepeatedVBase`; they show standard empty-member elision, distinct-address requirements for repeated empties, tail-padding reuse differences for POD vs non-POD, and difficult interactions with `dsize`/`nvsize` and virtual bases. Integration role: this guards Clang’s non-MS implementation of the attribute and its ABI-visible layout model; study note is that the file documents several non-obvious rules, especially that virtual-base placement ignores some otherwise reusable tail padding.
