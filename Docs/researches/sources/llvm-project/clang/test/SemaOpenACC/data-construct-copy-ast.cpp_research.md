# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-ast.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-copy-ast.cpp`
Purpose: AST regression test for `copy`-family clauses on `data` constructs, with deprecated aliases intentionally kept and warnings suppressed. `NormalUses` and templated `TemplUses` verify clause modifiers (`always`, `alwaysin`, `alwaysout`), NTTP substitution, array sections, and alias spellings `pcopy`/`present_or_copy` in both generic and instantiated AST. Integration role: primary AST contract for data-construct copy-style varlists. Risk: heavy dependence on modifier-printing order and alias node naming.
