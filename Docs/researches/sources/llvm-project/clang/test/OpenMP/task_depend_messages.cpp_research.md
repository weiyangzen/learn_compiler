# Research: sources/llvm-project/clang/test/OpenMP/task_depend_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_depend_messages.cpp`
- Purpose: broad negative test matrix for `task depend(...)`, covering syntax recovery, version-specific accepted keywords, locator forms, array sections/shaping, `depobj`, `iterator(...)`, and reserved locator `omp_all_memory`.
- Important configuration: `-verify` prefixes split expectations by OpenMP 4.5/5.0/5.1; same source is run for `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: local `vector`, incomplete `S1`, vector typedef `V`, `omp_depend_t`, lambdas, VLA-like array section syntax, and iterator declarations stress parser and semantic paths.
- Integration role: exercises OpenMP depend-clause parsing and semantic validation across standard revisions, especially addressability, section inference, iterator specifiers, and depobj typing.
- Risks/study notes: this file is very brittle to diagnostic wording and version feature changes; it is a good map of clause evolution from 4.5 to 5.1.
