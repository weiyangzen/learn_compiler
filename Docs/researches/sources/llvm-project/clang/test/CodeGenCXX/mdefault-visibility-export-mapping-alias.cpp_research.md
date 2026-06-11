# Research: sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping-alias.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mdefault-visibility-export-mapping-alias.cpp`
Verifies how `-mdefault-visibility-export-mapping={none,explicit,all}` interacts with AIX constructor/destructor aliases when `-mconstructor-aliases` is enabled. The file uses destructors of `A` and default-visible `B` to pin whether complete-object destructor aliases (`D1`) and base destructor definitions (`D2`) gain `dllexport`; risk is mismatched export decoration between alias symbols and underlying definitions.
