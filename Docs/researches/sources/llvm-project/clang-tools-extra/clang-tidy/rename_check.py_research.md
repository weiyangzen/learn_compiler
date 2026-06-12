# Research: sources/llvm-project/clang-tools-extra/clang-tidy/rename_check.py

## Purpose
Provides a maintenance script for renaming a clang-tidy check across implementation files, CMake lists, module registration, tests, documentation, and release notes.

## Important APIs/Data Structures
Key helpers are `replaceInFileRegex`, `replaceInFile`, `fileRename`, `deleteMatchingLines`, `getListOfFiles`, `adapt_cmake`, `adapt_module`, and `add_release_notes`. `main()` parses `old_check_name`, `new_check_name`, and optional `--check_class_name`, then derives module names and CamelCase check class names.

## Control Flow
The script derives old/new modules and check names, computes possible legacy header guards, and handles cross-module moves specially by deleting the old CMake/module entries. It walks the clang-tidy tree, tests, release notes, and check docs, renaming paths and replacing textual occurrences. If the check moves modules, it relocates implementation files, adjusts namespaces, adds the check to the new CMake/module registration, runs `add_new_check.py --update-docs`, and appends a release-notes entry.

## Dependencies
Uses Python standard modules `argparse`, `glob`, `io`, `os`, `re`, and `sys`. It depends on clang-tidy source layout conventions, module file names ending in `TidyModule.cpp`, docs under `../docs`, tests under `../test/clang-tidy/checkers`, and the neighboring `add_new_check.py`.

## Integration Points
This is a developer workflow tool rather than build code. It edits source, docs, tests, module registration, and release notes in place, so it integrates with check addition/rename review processes.

## Risks
The script uses broad textual replacements and regexes, so accidental replacement in unrelated prose or code is possible. It assumes sorted insertion formats in CMake/module files and a specific release-notes section structure. `os.system` does not check the result of `add_new_check.py`.

## Test/Build Signals
No direct tests are present in the listed file. Practical validation is repository diff review plus building clang-tidy and running docs/check tests after a rename.
