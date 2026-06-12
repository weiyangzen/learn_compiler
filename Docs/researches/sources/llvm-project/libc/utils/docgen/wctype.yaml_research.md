# Research: sources/llvm-project/libc/utils/docgen/wctype.yaml

## Purpose
Docgen metadata for `wctype` documenting standard/extension availability for macros and functions used by libc documentation generation.

## Important APIs/Data Structures
- Top-level YAML keys: `functions`.
- Header field: not present in this file.
- Function or entry names visible: `iswalnum`, `iswalnum_l`, `iswalpha`, `iswalpha_l`, `iswblank`, `iswblank_l`, `iswcntrl`, `iswcntrl_l`, `iswctype`, `iswctype_l`, `iswdigit`, `iswdigit_l`, plus 24 more.
- Macro names visible: None visible in this file.
- Merge/template references: None visible in this file.

## Control Flow
This file has declarative control flow: generator scripts read the mapping, sort or filter entries where applicable, and render generated headers, documentation, or expected fixtures from the data.

## Dependencies
- Generator dependencies: consumed by `docgen` scripts; merge references are None visible in this file.

## Integration Points
- Integrates with libc documentation generation by providing per-header standard metadata for functions and macros.

## Risks
Schema drift, misspelled symbol names, unsorted entries, or stale merge/template references can change generated output or make integration tests fail. Because the file is declarative, many errors surface only when the generator is run.

## Test/Build Signals
- Build signal is successful documentation generation using the YAML metadata; malformed keys or values should surface in docgen consumers.
