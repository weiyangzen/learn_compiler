# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsVE.def

Source group: `group-004786-f84bad7c458e`
Grouped report: `Docs/researches/groups/group-004786-f84bad7c458e_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsVE.def`
- Purpose: top-level VE builtin definition list used by Clang’s macro-based builtin database machinery.
- Important symbols/configuration:
  - The `TARGET_BUILTIN` fallback maps to `BUILTIN` when a caller has not provided target-aware handling.
  - It defines a small hand-written set of VE builtins first: `pack_f32*` helpers and `vm512` extract/insert operations.
  - `#include "clang/Basic/BuiltinsVEVL.gen.def"` injects the bulk of the VE vector-length builtin inventory.
  - `#undef BUILTIN` and `#undef TARGET_BUILTIN` enforce macro hygiene after inclusion.
- Dependencies: depends on the caller defining `BUILTIN`, on the builtin type-string format documented in `clang/Basic/Builtins.def`, and on the generated companion file `BuiltinsVEVL.gen.def`.
- Integration role: acts as the stable entry point for VE builtins. Consumers include this file under different macro definitions to materialize enums, declarations, tables, or metadata.
- Risks:
  - Inclusion order matters: the local hand-written definitions precede the generated block.
  - Macro misuse by includers can change how these entries are interpreted.
  - Type encodings are compact and opaque, so review errors are easy.
- Study notes:
  - Treat this file mostly as a wrapper around the generated VEVL list.
  - The only real local content to inspect closely is the macro fallback and the few explicit builtins before the include.
