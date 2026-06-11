# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-variable-templates_top_level.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-variable-templates_top_level.cpp`
Purpose: exhaustive top-level variable-template semantic suite: use sites, shadowing, ODR/redeclaration, explicit instantiation/specialization, narrowing, namespace placement, arrays, auto-deduced variable templates, and later-standard extensions. Important symbols: `pi`, `cpi`, many `pi0/pi1/pi2` variants, nested namespace tests, `Variadic`, and recent GH regressions around self-referential deduced `auto` variable templates. Dependencies are variable-template declaration/definition rules, specialization matching, explicit instantiation typing, and standard-version feature gates through C++26-era tests. Integration role: this is effectively the master regression file for top-level variable templates. Risk/study note: because it spans many standards and contains both accepted and rejected constructs, it is valuable for understanding where Clang treats variable templates like variables versus like templates.
