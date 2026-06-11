# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-hidden.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-hidden.cpp`
Small visibility regression ensuring a hidden derived class does not make the ABI support vtable `_ZTVN10__cxxabiv120__si_class_type_infoE` hidden. It guards against over-propagating user type visibility onto runtime support symbols.
