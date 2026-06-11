# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_2.cpp

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_template_2.cpp`
Purpose: covers the OpenMP `extension(allow_templates)` path, where declare-variant is allowed to bind template and non-template entities that otherwise would not match standard rules. Important symbols are the template families `also_before`, `also_after`, mismatch cases (`also_after_mismatch`, `also_before_mismatch`), and `only_def`, which exists only inside the variant region and checks that variant-only template definitions still materialize in the AST. Integration role: validates that Clang attaches `OMPDeclareVariantAttr` to both primary templates and concrete instantiations. Risks/study notes: the mismatch cases are the point; they show Clang still builds variant templates even when they are not selected for the ordinary base function.
