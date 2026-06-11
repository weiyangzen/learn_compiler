# Research: sources/llvm-project/clang/lib/AST/OSLog.cpp

Source group: `group-004835-a65b170eb53b`
Grouped report: `Docs/researches/groups/group-004835-a65b170eb53b_research.md`

## `sources/llvm-project/clang/lib/AST/OSLog.cpp`
- Purpose: analyzes constant OS log format strings and produces the serialized argument-buffer layout for `__builtin_os_log_format` and `__builtin_os_log_format_buffer_size`.
- Important symbols:
  - `OSLogFormatStringHandler`, a `FormatStringHandler` implementation that records per-specifier `ArgData`.
  - `getKind(...)` maps printf conversion kinds to `OSLogBufferItem::Kind` (`StringKind`, `WideStringKind`, `PointerKind`, `ObjCObjKind`, `ErrnoKind`, otherwise scalar).
  - `HandlePrintfSpecifier(...)` interprets precision, field width, privacy/sensitivity flags, and `%P`’s required length.
  - `computeLayout(...)` converts captured metadata into ordered `OSLogBufferItem`s, inserting mask/width/precision/count records before the payload item.
  - `computeOSLogBufferLayout(...)` selects the format-string argument based on builtin ID, parses the literal, then materializes `OSLogBufferLayout`.
- Dependencies: `FormatString` parsing, builtin IDs, `ASTContext` sizing APIs, `StringLiteral`, and `analyze_os_log` buffer item/layout types.
- Integration role: this is compile-time lowering support for Apple OS logging builtins; later codegen can serialize arguments exactly as this layout describes.
- Risks:
  - Assumes the format argument is a literal via `cast<StringLiteral>(IgnoreParenCasts())`; invalid callers trip assertions rather than recover.
  - `%P` is rejected unless a precision/count is supplied.
  - Top-level `computeOSLogBufferLayout` always returns `true`; malformed specifiers are only reflected indirectly through what the handler records.
- Study notes: the emitted layout is not just “one item per argument”; format metadata can inject extra buffer entries (`MaskKind`, width, precision, count) ahead of the actual argument.
