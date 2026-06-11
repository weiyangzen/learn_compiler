# Research: sources/llvm-project/clang/lib/Driver/Multilib.cpp

Source group: `group-004899-efd7b1d00586`
Grouped report: `Docs/researches/groups/group-004899-efd7b1d00586_research.md`

## `sources/llvm-project/clang/lib/Driver/Multilib.cpp`
- Purpose: provides multilib representation, selection, YAML deserialization, regex-based flag expansion, and custom multilib-flag handling.
- Important symbols/configuration:
  - `Multilib`: stores GCC/OS/include suffixes, flag constraints, optional exclusive-group, optional user-authored error.
  - `MultilibSet::select`: selects matching multilibs in reverse priority order, respecting `ExclusiveGroup` and placeholder error entries.
  - `processCustomFlags`: resolves `-fmultilib-flag=`-style custom values, applies defaults per declaration, and returns macro defines associated with chosen custom values.
  - `expandFlags`: augments raw flag sets using regex-driven `FlagMatcher`s.
  - YAML schema: `MultilibSetSerialization`, `MultilibSerialization`, `MultilibGroupSerialization`, `custom_flag::Declaration/ValueDetail` mapping traits and validation.
- Dependencies: LLVM YAML parser/traits, regex, version tuple, diagnostics via `Driver`, and small-set/string-set containers.
- Integration role: this is the data-driven multilib policy layer used by toolchains to map target/flag combinations to library/include directory variants.
- Risks:
  - Selection order matters: reverse iteration plus exclusive-group behavior encodes preference implicitly.
  - YAML validation is schema-level only; semantic misconfiguration can still yield empty or error-only selections.
  - Custom flag handling uses “last one wins” per declaration, which may surprise callers if repeated flags are accidental.
- Study notes: separate the concepts of raw flag matching, regex-expanded flags, and custom-flag declarations/defaults. The YAML version gate (`1.0`) is ABI/schema relevant.
