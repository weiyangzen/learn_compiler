# Research: sources/llvm-project/clang/lib/Lex/MacroInfo.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/MacroInfo.cpp`
Purpose: implements macro-definition metadata and directive-chain logic: macro structural equality, dump support, directive lookup across redefine/undef/visibility history, and module macro allocation.

Important symbols and behavior:
- `MacroInfo::MacroInfo` initializes definition flags such as function-like, varargs kinds, builtin status, disable/use state, and warning policies.
- `getDefinitionLengthSlow` computes byte length of replacement text from first/last token expansion locations via `SourceManager`.
- `isIdenticalTo` compares macro definitions either lexically or syntactically:
  - lexical mode requires identical parameter names and token spacing flags.
  - syntactic mode permits different parameter identifiers if they occupy equivalent parameter positions.
- `dump` prints macro flags, parameter names, and replacement tokens while preserving semantically meaningful leading space.
- `MacroDirective::getDefinition` walks a previous-directive chain to find the active definition plus nearest `#undef` and visibility state.
- `findDirectiveAtLoc` answers “which definition applied at location L?” with translation-unit ordering.
- `ModuleMacro::create` uses the preprocessor allocator plus tail allocation for override pointers.

Dependencies:
- `SourceManager` for source-order and definition-length calculations.
- `Preprocessor::getSpelling` for token spelling comparison.
- LLVM RTTI helpers (`dyn_cast`, `isa`, `cast`) for directive subtype dispatch.

Integration role:
- `MacroInfo` is the stable semantic record behind `#define`.
- `MacroDirective` models macro history over time, which matters for module import state, visibility, and location-sensitive lookup.
- `ModuleMacro` connects macros to Clang modules and override relationships.

Risks:
- `isIdenticalTo` mixes semantic and lexical comparison details; whitespace/start-of-line flags are easy to overlook but language-relevant.
- Directive history resolution is location-sensitive and depends on correct previous-chain ordering.
- `getDefinitionLengthSlow` assumes both ends of the macro definition live in one `FileID`.

Study notes:
- Separate three concepts while reading: current macro body (`MacroInfo`), historical chain (`MacroDirective`), and module ownership (`ModuleMacro`).
- The size static assert shows this type is layout-sensitive and optimized.
