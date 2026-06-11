# Research: sources/llvm-project/clang/lib/Headers/__stddef_max_align_t.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__stddef_max_align_t.h`
- Purpose: defines `max_align_t` with target/vendor-specific behavior.
- Important symbols/config: MSVC gets `typedef double max_align_t;`, Apple gets `long double`, and other targets get a struct aligned to both `long long` and `long double` to match GCC.
- Dependencies/integration: used by `<stddef.h>` and anything relying on maximum scalar alignment guarantees.
- Risks/study notes: alignment ABI is the whole point; platform branches are intentionally non-uniform to match existing ecosystems rather than a single abstract definition.
