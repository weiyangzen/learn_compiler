# Research: sources/llvm-project/clang-tools-extra/clang-doc/MDMustacheGenerator.cpp

## Purpose

`MDMustacheGenerator.cpp` implements clang-doc's Mustache-based Markdown generator. It renders Markdown from JSON intermediates using templates for records, namespaces, all-files, and index pages.

## Important APIs/data structures

- `MDMustacheGenerator` derives from `MustacheGenerator` and registers format `"md_mustache"`.
- Static template handles include `RecordTemplate`, `NamespaceTemplate`, `AllFilesTemplate`, and `IndexTemplate`.
- `setupTemplateFiles()` loads class, namespace, all-files, index, and comments templates from `ClangDocContext::MustacheTemplates`.
- Templates register the `"Comments"` partial.
- Template escape characters are overridden with an empty map so Markdown is not HTML-escaped.
- `generateDocForJSON()` renders JSON objects by type: record, namespace, all_files, or index.

## Control flow

Generation delegates to `MustacheGenerator::generateDocumentation()` with output directory name `md`. The shared Mustache pipeline first produces JSON, then this generator renders each JSON file with the matching Markdown template. Direct `generateDocForInfo()` is intentionally a no-op because this generator works from JSON.

## Dependencies

The file depends on `Generators.h`, LLVM JSON and raw stream types through that header, Mustache template support, and template path configuration stored in `ClangDocContext`.

## Integration points

It is registered in the generator registry under `"md_mustache"` and linked through `MDMustacheGeneratorAnchorSource`. It relies on `JSONGenerator` to produce Markdown-friendly JSON, including `all_files.json` in Markdown mode.

## Risks

Missing template map entries or template files fail setup. Only known JSON object types are rendered; unsupported files are silently skipped. Global static template state can persist between invocations. The empty escape map is intentional for Markdown but can allow raw HTML or special characters from comments/names to pass through unchanged.

## Test/build signals

Signals include registry lookup for `"md_mustache"`, successful loading of Markdown templates and comments partial, rendered record/namespace/index/all-files Markdown, correct behavior with special Markdown characters, and successful generation through the JSON intermediate directory.
