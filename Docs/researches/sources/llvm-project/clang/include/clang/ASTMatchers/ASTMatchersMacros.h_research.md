# Research: sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersMacros.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersMacros.h`
- Purpose: macro DSL for defining matcher factories and their backing matcher classes in one place, minimizing boilerplate for AST matcher authors.
- Important symbols/macros:
  - Simple factories: `AST_MATCHER_FUNCTION`, `AST_MATCHER_FUNCTION_P`.
  - Typed matchers: `AST_MATCHER`, `AST_MATCHER_P`, `AST_MATCHER_P2`.
  - Polymorphic matchers: `AST_POLYMORPHIC_SUPPORTED_TYPES`, `AST_POLYMORPHIC_MATCHER`, `AST_POLYMORPHIC_MATCHER_P`, `AST_POLYMORPHIC_MATCHER_P2`.
  - Type traversal matchers: `AST_TYPE_TRAVERSE_MATCHER(_DECL/_DEF)`, `AST_TYPELOC_TRAVERSE_MATCHER(_DECL/_DEF)`.
  - Regex-based matchers: `AST_MATCHER_REGEX`, `AST_POLYMORPHIC_MATCHER_REGEX`.
- Dependencies: built directly on internal machinery from `ASTMatchersInternal.h`; uses `CLANG_ABI` for extern matcher declarations and `llvm::Regex`.
- Integration role: public matcher headers/macros expand into `internal::matcher_*` classes implementing `MatcherInterface` and return typed or polymorphic matcher objects. This is the authoring surface for most hand-written matchers in Clang.
- Risks / subtle points:
  - Macro expansion places implementation classes in `internal`; ODR issues are possible if users define same matcher names across TUs without namespace isolation.
  - Overload forms synthesize typedefs like `DefineMatcher_Type0`; these are part of overload-resolution scaffolding and are easy to break with signature changes.
  - Type traversal macros depend on exact member function names (`FunctionName`, `FunctionNameLoc`, `FunctionNameType` patterns).
- Study notes: useful to pair with `ASTMatchersInternal.h`; every macro maps almost mechanically to `MatcherInterface` subclasses plus a convenience constructor.
