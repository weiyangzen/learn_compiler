# Research: sources/llvm-project/clang-tools-extra/clang-doc/MDGenerator.cpp

## Purpose

`MDGenerator.cpp` implements clang-doc's legacy direct Markdown generator. It writes Markdown files from `Info` objects without using the JSON/Mustache pipeline and creates top-level Markdown indexes.

## Important APIs/data structures

- Helper formatters include `genItalic()`, `genEmphasis()`, `genReferenceList()`, `writeLine()`, `writeHeader()`, `writeSourceFileRef()`, and `writeNameLink()`.
- `TableCommentWriter` renders comments safely inside Markdown table cells with HTML line breaks.
- `writeDescription()` recursively renders `CommentInfo` trees.
- `genMarkdown()` overloads render enums, functions, namespaces, records, and typedef placeholders.
- `serializeIndex()` writes `all_files.md`; `genIndex()` writes `index.md`.
- `MDGenerator` registers format `"md"` and implements documentation, per-info generation, and resource creation.

## Control flow

`generateDocumentation()` creates directories from each info's relative path, groups infos by `<base>.md`, opens each output file, and dispatches `generateDocForInfo()`. Per-info generation calls a type-specific Markdown renderer. `createResources()` separately emits `all_files.md` and `index.md` from the context index.

## Dependencies

The file depends on `Generators.h`, `Representation.h`, LLVM array/string/path/filesystem/raw stream/format utilities, and Clang access-spelling helpers through included generator infrastructure.

## Integration points

This generator is registered in `GeneratorRegistry` as `"md"` and can be selected by the clang-doc tool. It consumes the reduced `Info` map directly, unlike `MDMustacheGenerator`, and uses `ClangDocContext` for output directory, project name, repository URL, and index data.

## Risks

Markdown coverage is incomplete: typedef generation is a TODO, and concepts, variables, and friends are ignored as top-level output. The repository link format appears fragile because URL and anchor placement are manually formatted. Multiple infos targeting the same file append sequential output. Comment rendering supports only a practical subset of comment semantics.

## Test/build signals

Signals include generated namespace, record, enum, and function Markdown; correct links for nested references; valid `all_files.md` and `index.md`; source location rendering with and without repository URLs; table-safe enum member comments; and graceful no-op behavior for unsupported info types.
