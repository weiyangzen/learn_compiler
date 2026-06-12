# Research: sources/llvm-project/lldb/include/lldb/Host/XML.h

## Purpose
Declares optional XML and Apple property-list helpers used when libxml support is available.

## Important APIs/Data Structures
`XMLNode`, `XMLDocument`, and `ApplePropertyList`; callback aliases for node and attribute iteration; methods for parsing files, navigating nodes/siblings/children/attributes, reading text/float values, error collection, XML availability, plist key lookup, string extraction, and structured-data conversion.

## Control Flow
When XML is enabled, `XMLDocument` parses a file and returns root/node wrappers. `XMLNode` traverses and iterates document structure. `ApplePropertyList` parses plist XML, retrieves values by key, and can convert content to `StructuredData`.

## Dependencies
Depends on generated `Config.h`; conditionally uses libxml `xmlreader.h`; otherwise opaque void pointers. Also uses functions, strings, vectors, LLVM `StringRef`, `StreamString`, `StructuredData`, and LLDB private types.

## Integration Points
Used by host and platform code that needs XML/plist parsing while allowing LLDB to build without libxml.

## Risks
All behavior is conditional on XML support. Opaque node/document pointers require careful lifetime management. Error callbacks must collect parse diagnostics without leaking libxml state.

## Test/Build Signals
Tests should cover XML-enabled parsing/traversal, missing/invalid files, attribute iteration, plist value lookup, structured-data conversion, and XML-disabled behavior.
