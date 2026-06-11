# Research: sources/llvm-project/clang/test/OpenMP/nvptx_declare_variant_implementation_vendor_codegen.cpp

Source group: `group-005883-da2082a7ce32`
Grouped report: `Docs/researches/groups/group-005883-da2082a7ce32_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_declare_variant_implementation_vendor_codegen.cpp`
- Purpose: validates `declare variant` selection using `match(implementation={vendor(...)})`, including scored vendors and multi-vendor lists.
- Important symbols/configuration: `vendor(llvm)` is the dominant matcher; `prio_()` and `prio1_()` exercise score precedence; linkage cases use `extern "C"` wrappers. Expected surviving returns are `2,3,4,5,11,16,19,25,27,28,29`.
- Dependencies/integration: same host/device + PCH workflow as the device-kind test. The test depends on Clang recognizing itself as `vendor(llvm)` during variant resolution.
- Risks/study notes: scored matches are the main subtlety, especially where multiple variants apply. `fn2()` is notable because `vendor(llvm, ibm)` should still select the variant in the LLVM toolchain.
