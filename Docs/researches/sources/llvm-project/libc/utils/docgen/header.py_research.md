# Research: sources/llvm-project/libc/utils/docgen/header.py

## Purpose
- Models where docgen should find a libc header metadata file, implementation sources, and macro definitions.

## Important APIs/Data Structures
- `Header.__init__` derives docgen, libc, source, include YAML, and macro roots from a header name.
- `macro_file_exists` detects macro definition availability from macro headers or include YAML macro values.
- `fns_dir_exists` checks for a source implementation directory.
- `implements_fn` searches for `<function>.cpp` under the header source directory.
- `implements_macro` searches macro files and include YAML for a macro definition.
- `__get_macro_files` maps nested header names to hyphenated macro-file globs.

## Control Flow
- Docgen constructs `Header`, then repeatedly asks it whether functions/macros are implemented while printing status tables.

## Dependencies
- Uses `pathlib.Path`, `typing.Generator`, and lazy `yaml` imports for include YAML parsing.
- Assumes the docgen directory is two levels below the libc root.

## Integration Points
- Imported by `docgen.py` as the implementation-status backend for YAML reports.

## Risks
- `rstrip(".h")` removes any trailing dot or `h` characters rather than only the `.h` suffix.
- Macro detection by text search can miss unusual formatting or false-match comments.

## Test/Build Signals
- Python definitions detected: Header; file length: 116 lines.
