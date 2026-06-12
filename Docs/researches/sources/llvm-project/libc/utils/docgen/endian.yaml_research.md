# Research: sources/llvm-project/libc/utils/docgen/endian.yaml

## Purpose
- Docgen metadata for the `endian.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 15 entries
- Representative entries: macro `LITTLE_ENDIAN`, macro `BIG_ENDIAN`, macro `BYTE_ORDER`, macro `be16toh`, macro `be32toh`, macro `be64toh`, macro `htobe16`, macro `htobe32`, macro `htobe64`, macro `htole16`, macro `htole32`, macro `htole64`.
- Metadata keys used: `in-latest-posix`.

## Control Flow
- `docgen.py` loads this YAML, validates that each listed item carries at least one recognized standard/reference key, then emits RST tables sorted by item name.

## Dependencies
- Depends on the schema consumed by `sources/llvm-project/libc/utils/docgen/docgen.py`.
- Implementation status is resolved by `Header` helpers against function implementation directories and macro definition files when docgen runs.

## Integration Points
- Integrated as one selectable header input for the docgen command-line choice list; the generated RST contributes to libc header status documentation.

## Risks
- YAML syntax or indentation errors will break `yaml.safe_load` or misclassify entries.
- Missing required reference keys trigger `DocgenAPIFormatError` in `check_api`.
- Duplicate macro/function names can be collapsed by YAML parsing before docgen sees them.

## Test/Build Signals
- Parsed sections: 0 functions, 15 macros; file length: 32 lines.
