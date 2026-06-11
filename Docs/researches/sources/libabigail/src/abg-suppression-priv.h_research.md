# Research: sources/libabigail/src/abg-suppression-priv.h

Source group: `group-004739-8b860bf1afb3`
Grouped report: `Docs/researches/groups/group-004739-8b860bf1afb3_research.md`

## `sources/libabigail/src/abg-suppression-priv.h`

- Purpose: private state and helper declarations for the suppression engine; this file defines the hidden `priv` layouts behind public suppression classes.
- Important symbols: `suppression_base::priv` stores label/drop/artificial flags plus binary-name and SONAME regexes; `function_suppression::parameter_spec::priv` and `function_suppression::priv` store function match criteria; `variable_suppression::priv` stores variable criteria; `type_suppression::priv` stores type-name filters, type/reach-kind filters, insertion-range-related state, source-location keep rules, changed-enumerator filters, and strict flexible-array-conversion flags.
- Dependencies/configuration: uses libabigail regex wrappers (`abg-regex.h`), forward declarations, smart-pointer utilities, and public suppression APIs. Regex compilation is lazy via mutable cached `regex_t_sptr` members.
- Integration role: this header is the storage contract used by `abg-suppression.cc`; nearly every public suppression getter/setter or matcher delegates into these cached fields and helper methods like `matches_soname` / `matches_binary_name`.
- Risks: lazy regex compilation happens inside `const` methods by mutating cached members, so thread-safety depends on higher-level synchronization. Matching helpers return `false` when no related property exists, which is intentional but easy to misuse if a caller expects “no constraint” semantics.
- Study notes: the `type_suppression::priv` fields reveal the full feature set supported by the parser: kind/reach filtering, source-location exclusions, member-presence constraints, insertion ranges, enum-enumerator targeting, and special handling for flexible array member conversions.
