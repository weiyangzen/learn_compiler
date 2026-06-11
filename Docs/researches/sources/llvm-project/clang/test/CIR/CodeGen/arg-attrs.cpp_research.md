# Research: sources/llvm-project/clang/test/CIR/CodeGen/arg-attrs.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/arg-attrs.cpp`
- Purpose: verifies parameter and return pointer attributes such as `nonnull`, `noundef`, `align`, and `dereferenceable`.
- Key symbols: `Struct::this_func`, `Struct::arg_attr`, `Aligned32::method`, `aligned_ref`, `return_int_ref`, `return_aligned_ref`, `caller`.
- Configuration: compares CIR against both CIR-to-LLVM and classic codegen; deliberately includes an incomplete type reference and an over-aligned class.
- Integration role: tests CIR’s ability to attach ABI-relevant pointer attributes to implicit `this`, reference parameters, and reference returns.
- Risks/study notes: the `Struct s` by-value parameter exposes a divergence: CIR lowers it as a record value in its own pipeline while classic LLVM uses `byval`; that difference is intentional and worth tracking when comparing downstream ABI behavior.
