# Research: sources/llvm-project/clang/test/AST/ast-dump-record-definition-data.cpp

Source group: `group-005027-eb5f774b3519`
Grouped report: `Docs/researches/groups/group-005027-eb5f774b3519_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-record-definition-data.cpp`

Purpose: text-mode counterpart to the JSON test. It verifies that plain `-ast-dump` prints the expected `DefinitionData` keywords for the same family of C++ record-property cases.

Important configuration: there are two execution modes. One runs `-ast-dump` directly; the other serializes to PCH with `-emit-pch`, reloads with `-include-pch`, dumps with `-ast-dump-all /dev/null`, normalizes output through `sed`, and then runs `FileCheck -strict-whitespace`. This explicitly tests both normal AST construction and deserialized ASTs.

Important symbols: the same lambda examples and record pairs appear here, but the checks are concise keyword-presence assertions such as `generic`, `lambda`, `pass_in_registers`, `empty`, `aggregate`, `standard_layout`, `trivially_copyable`, `pod`, `trivial`, `polymorphic`, `abstract`, `literal`, `has_user_declared_ctor`, `has_constexpr_non_copy_move_ctor`, `has_mutable_fields`, `has_variant_members`, and `can_const_default_init`. Each struct is minimized to isolate one trait transition.

Dependencies and integration role: depends on `clang_cc1`, PCH serialization/deserialization, `sed`, and `FileCheck`. It is the lower-noise regression layer for human-readable AST dumps, complementing the JSON test by checking semantic labels rather than full structured payloads.

Risks: still somewhat fragile because it matches dump wording and declaration layout, but it is less brittle than the JSON test since it avoids offsets, IDs, and most nested structure. The serialization leg specifically guards against deserialization losing or mutating `DefinitionData`.

Study notes: this is the faster file to read first if the goal is understanding which source patterns flip which `DefinitionData` bits. The JSON file then expands those same cases into exact structured output and implicit member details.
