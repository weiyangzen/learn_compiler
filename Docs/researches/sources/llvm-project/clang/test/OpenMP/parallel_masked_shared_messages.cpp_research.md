# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_shared_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_shared_messages.cpp`
Purpose: diagnostics for `shared` on `parallel masked`. It validates parsing, legal variable kinds (including arrays, objects, consts), rejects threadprivate items, and checks conflicts with `private`/`firstprivate`, including nested propagation through enclosed `parallel masked` regions with references like `j`. Study note: this is a simpler data-sharing contract test; risk is mostly in conflict-diagnostic wording.
