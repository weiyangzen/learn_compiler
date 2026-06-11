# Research: sources/llvm-project/clang/test/CodeGenCXX/static-initializer-branch-weights.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/static-initializer-branch-weights.cpp`
Validates branch-weight metadata on lazy initialization checks for static locals and thread-local statics, while ensuring global or inline global initializers do not gain `!prof`. `S`, `A`, `B<T>`, `f()`, and `tls_init()` are the relevant symbols. The integration role is subtle optimizer guidance; wrong metadata placement can perturb hot/cold modeling or indicate the wrong initialization path classification.
