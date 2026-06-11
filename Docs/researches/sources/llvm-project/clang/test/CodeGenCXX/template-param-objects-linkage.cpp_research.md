# Research: sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-linkage.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/template-param-objects-linkage.cpp`
Checks linkage of synthesized template parameter objects based on the linkage of their structural type or referenced globals. `S{"a"}` should become `linkonce_odr`, anonymous-namespace `UN{"b"}` should be internal, and `Foo{&m}` vs `Foo{&n}` should track public vs internal pointee linkage. The failure mode is almost entirely about incorrect linkage class on synthesized constants.
