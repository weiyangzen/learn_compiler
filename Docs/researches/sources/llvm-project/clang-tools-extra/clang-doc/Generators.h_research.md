# Research: sources/llvm-project/clang-tools-extra/clang-doc/Generators.h

## Purpose

`Generators.h` declares clang-doc's generator interface, generator registry, shared generator utilities, and the base class used by Mustache-backed formats.

## Important APIs/data structures

- `Generator` declares `generateDocumentation()`, `createResources()`, `generateDocForInfo()`, and static `addInfoToIndex()`.
- `GeneratorRegistry` is an LLVM registry of generator implementations.
- `findGeneratorByName()`, `getTagType()`, and `createFileOpenError()` provide shared lookup and formatting helpers.
- `MustacheTemplateFile` owns a template buffer, Mustache context, allocator, and partial registration/rendering helpers.
- `MustacheGenerator` extends `Generator` with template setup, JSON-to-doc rendering, relative-root calculation, type detection, and a common `generateDocumentation()` implementation.
- Generator anchor externs force linker inclusion for YAML, MD, HTML, JSON, and Mustache MD registrations.

## Control flow

Concrete generators register with `GeneratorRegistry`. Non-Mustache generators implement `generateDocumentation()` and `generateDocForInfo()` directly. Mustache generators implement template setup and JSON rendering while reusing the common flow that generates JSON first and then renders output files from that JSON.

## Dependencies

The header depends on `Representation.h`, LLVM error handling, JSON, Mustache, registry support, memory buffers, bump-pointer allocation, and string saving.

## Integration points

It is included by all generator implementations and by code that looks up generator formats. It also exposes `MustacheTemplateFile` for HTML and Mustache Markdown template loading.

## Risks

Generator implementations must honor the interface contract for both direct info generation and resource creation. Mustache templates are loaded from paths in `ClangDocContext`; missing keys or invalid files surface at generation time. Anchor variables must stay aligned with available generator translation units.

## Test/build signals

Signals include successful registry instantiation, correct compile/link of all anchor externs, template partial loading, JSON rendering for Mustache formats, and error propagation for missing files or unknown generator names.
