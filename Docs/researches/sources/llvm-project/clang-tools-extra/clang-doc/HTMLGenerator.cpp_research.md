# Research: sources/llvm-project/clang-tools-extra/clang-doc/HTMLGenerator.cpp

## Purpose

`HTMLGenerator.cpp` implements clang-doc's Mustache-based HTML output generator. It renders namespace, record, and index JSON files into HTML and copies CSS/JavaScript resources into the output tree.

## Important APIs/data structures

- `HTMLGenerator` derives from `MustacheGenerator` and registers format `"html"`.
- Static `NamespaceTemplate`, `RecordTemplate`, and `IndexTemplate` cache loaded templates.
- `setupTemplateFiles()` loads namespace, class, index, comment, function, enum, head, navbar, and alias templates from `ClangDocContext::MustacheTemplates`.
- `setupTemplateResources()` injects `ProjectName`, stylesheet paths, script paths, and `Homepage` into JSON before rendering.
- `generateDocForJSON()` chooses the appropriate template for namespace, record, or index JSON.
- `createResources()` copies user stylesheets and JavaScript files into `<out>/html`.

## Control flow

Generation delegates to `MustacheGenerator::generateDocumentation()` with `DirName` fixed to `html`. Template setup converts template paths to native format and registers partials. For each JSON file, the generator adds resource metadata with paths relative to that HTML file and renders the correct template. Resource creation copies configured assets after or around documentation generation as directed by the caller.

## Dependencies

The file depends on `Generators.h`, `Representation.h`, clang-doc support file copying, LLVM JSON, Mustache, error, filesystem, and path utilities.

## Integration points

It is registered in `GeneratorRegistry` and linked through `HTMLGeneratorAnchorSource`. It consumes JSON produced by `JSONGenerator` and template paths/assets prepared in `ClangDocContext`.

## Risks

Only namespace, record, and index object types render; other JSON info types are ignored by this generator. Incorrect relative path computation can break CSS/JS links and homepage links. Missing template keys or resource files produce generation errors. Static template objects imply process-global state across invocations.

## Test/build signals

Signals include registry lookup for `"html"`, successful loading of all HTML templates/partials, generated HTML for namespaces, records, and index pages, copied stylesheet/script resources, and valid relative links from nested output directories.
