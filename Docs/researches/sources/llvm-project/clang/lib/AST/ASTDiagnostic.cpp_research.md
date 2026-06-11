# Research: sources/llvm-project/clang/lib/AST/ASTDiagnostic.cpp

Source group: `group-004820-5e0b094aeabb`
Grouped report: `Docs/researches/groups/group-004820-5e0b094aeabb_research.md`

## `sources/llvm-project/clang/lib/AST/ASTDiagnostic.cpp`
Purpose: diagnostic-side formatting for AST-backed arguments, especially `QualType` pretty-printing, selective desugaring, template-diff rendering, and UTF code-unit display. This is the bridge between internal AST/type structures and user-facing diagnostic text.

Important symbols/configuration:
- `desugarForDiagnostic(ASTContext &, QualType, bool &)`: central selective desugaring routine. It strips “unhelpful” sugar (`UsingType`, `ParenType`, `MacroQualifiedType`, `AttributedType`, `AdjustedType`, sugared `AutoType`, some template/array/function forms) while preserving special cases that should stay sugared (`va_list`, Objective-C magic types, vector types, anon-type primary typedefs).
- `ConvertTypeToDiagnosticString(...)`: decides whether to print plain `'T'`, `'T' (aka 'U')`, or vector decorations. It also suppresses repeated `aka` output and can force `aka` when multiple distinct types stringify identically in the same diagnostic.
- `FormatASTNodeDiagnosticArgument(...)`: main dispatcher for `DiagnosticsEngine::ArgumentKind`; formats address spaces, qualifiers, qualtypes, decl names, decl contexts, attributes, expressions, and template diff pairs.
- `TemplateDiff`: large internal formatter for template-specialization differences. It builds a `DiffTree`, compares template/type/non-type/template-template arguments, and emits either inline or tree-formatted diff output with optional color highlighting.
- `FormatUTFCodeUnitAsCodepoint(unsigned, QualType)`: prints a single UTF code unit either as escaped UTF-8 text or `<HEX>` when the code unit is not a standalone code point.

Dependencies:
- Heavy dependence on Clang AST internals: `ASTContext`, `QualType`, `Type` hierarchy, `TemplateArgument`, `Decl`/`Expr` classes, Objective-C type nodes, lambda detection, attributes.
- Uses LLVM support utilities for strings, UTF conversion, formatting, `APSInt`, `raw_ostream`, and `SmallVector`.

Integration role:
- This file is on the critical path for human-readable diagnostics emitted by semantic analysis and template/type checking.
- `FormatASTNodeDiagnosticArgument` is the public hook consumed by the diagnostics engine when AST payloads are interpolated into messages.
- Template diff support is especially important for explaining mismatched template arguments in a compact but structured way.

Risks:
- Very branch-heavy desugaring logic; new `Type` subclasses or template argument forms can silently degrade diagnostic quality if not added here.
- `TemplateDiff` has many special cases and asserts; unsupported argument kinds such as `StructuralValue` explicitly fall back poorly.
- String-based ambiguity handling (`ForceAKA`) depends on printed forms, so printing-policy changes can affect diagnostic behavior.
- Comments note known gaps: repeated `std::string` cost, incomplete `ak_declcontext` repeated-desugar handling, and missing APValue/structural NTTP diffing.

Study notes:
- Read `desugarForDiagnostic` first; it defines the file’s “user-friendly type text” policy.
- Then trace `ConvertTypeToDiagnosticString` to see when desugared output is actually surfaced.
- `TemplateDiff::DiffTemplate` plus `TreeToString` are the core compare/emit phases; the rest of `TemplateDiff` mostly normalizes specific argument categories for those phases.
- The file prefers preserving familiar spelling over canonical truth when canonicalization would harm readability.
