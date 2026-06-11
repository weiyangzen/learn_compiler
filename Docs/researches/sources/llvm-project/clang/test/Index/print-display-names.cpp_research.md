# Research: sources/llvm-project/clang/test/Index/print-display-names.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-display-names.cpp`
Purpose: verify user-facing display names and “pretty” cursor printing for templates, explicit instantiations, and specializations. It compares `all-display` output with terse pretty-printing policy output.

Important symbols/configuration: `ClassTmpl`, typedef `Integer`, explicit class instantiation, `f`, templated `g`, and specialization `g<int>`. Dependencies are libclang display-name formatting and template argument rendering. Risk is output-format sensitivity more than semantic instability.

Study notes: this file is useful for understanding the distinction between canonical cursor identity and presentation-layer formatting.
