# Research: sources/llvm-project/clang/test/CodeCompletion/uninstantiated_params.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/uninstantiated_params.cpp`
Purpose: ensures completion shows parameter types from uninstantiated template members correctly. Key symbols are `unique_ptr<T>::pointer` and `reset(pointer ptr = pointer())`; integration role is pretty-printing dependent typedefs in completion text; risk is losing default-argument or typedef spelling.
