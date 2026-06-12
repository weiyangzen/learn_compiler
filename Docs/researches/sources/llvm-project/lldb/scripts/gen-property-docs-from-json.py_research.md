# Research: sources/llvm-project/lldb/scripts/gen-property-docs-from-json.py

## Purpose
This script generates LLDB settings documentation in Markdown/MyST format from JSON property definitions. It groups settings by dotted paths and emits `lldbsetting` directive blocks with type, description, and default value metadata.

## Important APIs/data structures
`Property` normalizes a JSON definition into `name`, `path`, `type`, `description`, and optional `default`. `PropertyTree` is a dataclass containing nested `items`. `PropertyGroup` is a typed-dict shape for grouped properties, though the tree is the active structure. Functions include `append_property`, `wrap_inline_code`, `print_property`, `print_tree`, and `main`.

## Control flow
`main` parses output path and input JSON files, creates a root tree, loads each JSON object, skips tablegen metadata keys and non-`Property` records, appends each property to the path tree, and writes a static header plus recursively sorted property/group output.

## Dependencies
It uses standard `argparse`, `json`, `re`, `dataclasses`, and typing helpers. The generated directive assumes LLDB docs support for the `lldbsetting` MyST/Sphinx extension.

## Integration points
This script integrates LLDB TableGen/JSON property metadata with documentation generation. Its output is intended for LLDB documentation pages listing settings and their defaults.

## Risks
The script assumes specific JSON field names such as `Name`, `Path`, `Type`, and `!superclasses`. Default handling only covers unsigned, boolean, and string defaults. Description text is written directly, so malformed markup in JSON propagates to docs. Dotted paths are treated as hierarchy without escaping.

## Test/build signals
Signals are successful doc generation from real property JSON inputs and successful Sphinx/MyST documentation builds. Focused tests should cover tree nesting, default rendering with backticks, metadata skipping, and sorted output.
