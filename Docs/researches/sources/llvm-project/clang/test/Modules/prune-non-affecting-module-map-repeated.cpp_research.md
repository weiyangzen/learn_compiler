# Research: sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-repeated.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-repeated.cpp`
Purpose: similar SLoc-usage regression, but for repeated command-line and imported module-map files without the textual-only wrinkle. Important expectation is that command-line maps (`base.map`, `mod4.map`) appear twice while transitively imported maps (`mod1..mod3`) appear once. Integration role is deduplication of module-map source locations.
