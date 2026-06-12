# Research: sources/llvm-project/clang-tools-extra/clang-tidy/add_new_check.py

## Purpose
scaffolds new clang-tidy checks across source, header, CMake, module registration, docs, tests, and indexes.

## Important APIs/Data Structures
- `name`
- `adapt_cmake`
- `write_header`
- `write_implementation`
- `get_module_filename`
- `adapt_module`
- `add_release_notes`
- `write_test`
- `get_actual_filename`
- `update_checks_list`
- `write_docs`
- `get_camel_name`
- `get_camel_check_name`
- `main`

Diagnostics and rewrite messages:
- `function %%0 is insufficiently awesome`
- `insert 'awesome'`

## Control Flow
The command-line script parses module and check names, computes naming variants, updates CMake and module registration, writes header/source/test/doc templates, updates generated documentation indexes and release notes, and reports or formats the changed files.

## Dependencies
Depends on Python standard libraries for argument parsing, filesystem edits, regex processing, text wrapping, and process exit handling, plus the expected clang-tidy source, docs, and test layout.

## Integration Points
Integrated as a developer utility rather than a runtime check; it writes files that must then pass normal clang-tidy build, documentation, and lit test workflows.

## Risks
fix-its must preserve precedence, overload resolution, include style, and formatting.

## Test/Build Signals
Signals are a successful dry run on a scratch check name, idempotent CMake insertion, generated docs/tests, and passing clang-tools lint or lit tests for the scaffold.
