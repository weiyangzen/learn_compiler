# Research: sources/llvm-project/clang-tools-extra/clangd/SymbolDocumentation.h

## Purpose

`SymbolDocumentation.h` declares `SymbolDocCommentVisitor`, clangd's helper for parsing Doxygen comments into a flatter structure suitable for hover, completion, and other symbol-documentation consumers.

The class accepts either an already parsed `comments::FullComment` or a raw documentation string that is reparsed after markdown-oriented preprocessing.

## Important APIs/Data Structures

- Constructors:
  - `SymbolDocCommentVisitor(comments::FullComment *, const CommentOptions &)`.
  - `SymbolDocCommentVisitor(StringRef Documentation, const CommentOptions &)`.
- Query methods: `isParameterDocumented()`, `isTemplateTypeParmDocumented()`, `hasBriefCommand()`, `hasReturnCommand()`, `hasDetailedDoc()`.
- Markup/string emitters: `detailedDocToMarkup()`, `briefToMarkup()`, `returnToMarkup()`, `retvalsToMarkup()`, `parameterDocToMarkup()`, `parameterDocToString()`, `templateTypeParmDocToMarkup()`, `templateTypeParmDocToString()`.
- Visitor hooks: `visitBlockCommandComment()`, `visitParagraphComment()`, `visitParamCommandComment()`, `visitTParamCommandComment()`.
- Stored state: `BriefParagraph`, `ReturnParagraph`, `RetvalCommands`, `BlockCommands`, `Parameters`, `TemplateParameters`, `FreeParagraphs`, and `CommentPartIndex`.
- `preprocessDocumentation()`: raw-string preprocessing hook implemented in the `.cpp`.

## Control Flow

The constructors populate internal comment-part state by visiting comment blocks. The raw-string constructor first rebuilds a parseable Doxygen comment buffer, parses it through Clang's comment parser, visits the resulting blocks, and then promotes the first free paragraph to brief text if no explicit brief was found.

Consumers query whether specific sections exist, then ask the visitor to append those sections to markup or string outputs. The class stores references to comment AST nodes allocated in its internal bump allocator for raw strings or provided by the caller for parsed comments.

## Dependencies

The header depends on clangd `support/Markup`, Clang comment AST/lexer/parser/sema/visitor APIs, Clang `SourceManager`, LLVM `StringRef` and `raw_ostream`, plus standard string support.

## Integration Points

- Used by hover and completion paths that need structured symbol documentation.
- Integrates with Clang's comment parser and command trait system.
- Emits clangd markup primitives rather than directly emitting LSP markup strings.
- The raw-string path allows documentation stored in indexes to be reinterpreted consistently with source comments.

## Risks

- The class stores raw pointers to comment AST nodes; object lifetime must cover all later emitter calls.
- Raw-string parsing installs an ignoring diagnostics consumer, so parser warnings do not reach callers.
- Documentation categorization is Doxygen-command-specific and must be updated if new commands need special rendering.
- The raw constructor uses mock source text and comment markers, so exact source locations are not meaningful.

## Test/Build Signals

Tests should compile this header against Clang comment APIs and verify both constructor paths. Behavioral tests should cover section detection, parameter/template parameter lookups, detailed-doc ordering, brief fallback, and empty/null documentation.
