# Research: sources/llvm-project/llvm/include/llvm/Support/ARMBuildAttributes.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ARMBuildAttributes.h`
Defines ARM ELF `.ARM.attributes` tag IDs and legal encoded values from the ARM ABI, plus `getARMAttributeTags()` for tag-name lookup. Important symbols are `AttrType`, `CPUArch`, `CPUArchProfile`, and the large anonymous enum of per-tag values; these are consumed by assemblers, object writers/parsers, and diagnostics that must agree on ABI-stable numeric encodings. Main risk is accidental misuse of overlapping legacy/current tag values (`ABI_align*`, `MPextension_use_old`) or treating convenience values as interchangeable across tags.
