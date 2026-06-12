# Research: sources/linux/scripts/checkincludes.pl

## Purpose

`checkincludes.pl` finds duplicate `#include` directives in source files and can optionally remove duplicate include lines in place.

## Important APIs and Data Structures

- CLI accepts `-r` for removal mode followed by one or more files.
- `%includedfiles` counts included paths per file.
- `@file_lines` stores original file content for rewrite mode.
- `$dup_counter` tracks duplicate findings or removals.

## Control Flow

The script parses options, then processes each file. In report mode, it counts include paths matching `# include <...>` or `# include "..."` and prints any path included more than once. In removal mode, it rewrites the file, skipping duplicate include lines until only one include for each path remains, and reports how many lines were removed per file.

## Dependencies

It depends on Perl and read/write access to target files when `-r` is used. It does not interpret preprocessor conditionals or macros.

## Integration Points

Developers use it as a source-cleanup helper for duplicate includes. It is not part of semantic include dependency computation; it is a lint-style tool.

## Risks

Removal mode can be unsafe when duplicate includes are intentionally inside different `#ifdef` branches, because the script does not model preprocessing. The include regex handles common includes but not all possible macro-based or multi-line include forms.

## Test and Build Signals

Signals include duplicate warnings in report mode, `removed N duplicate includes` lines in removal mode, and `No duplicate includes found.` when no duplicates are detected.
