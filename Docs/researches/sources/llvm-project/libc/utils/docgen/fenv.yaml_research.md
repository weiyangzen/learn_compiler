# Research: sources/llvm-project/libc/utils/docgen/fenv.yaml

## Purpose
- Docgen metadata for the `fenv.h` header, listing standardized functions and/or macros and the C/POSIX references used to render libc implementation-status documentation.

## Important APIs/Data Structures
- macros: 19 entries
- functions: 17 entries
- Representative entries: macro `FE_ALL_EXCEPT`, macro `FE_DEC_DOWNWARD`, macro `FE_DEC_TONEAREST`, macro `FE_DEC_TONEARESTFROMZERO`, macro `FE_DEC_TOWARDZERO`, macro `FE_DEC_UPWARD`, macro `FE_DFL_ENV`, macro `FE_DFL_MODE`, macro `FE_DIVBYZERO`, macro `FE_DOWNWARD`, macro `FE_INEXACT`, macro `FE_INVALID`, function `fe_dec_getround`, function `fe_dec_setround`, function `feclearexcept`, function `fegetenv`, function `fegetexceptflag`, function `fegetmode`, function `fegetround`, function `feholdexcept`, function `feraiseexcept`, function `fesetenv`, function `fesetexcept`, function `fesetexceptflag`.
- Metadata keys used: `c-definition`, `in-latest-posix`.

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
- Parsed sections: 17 functions, 19 macros; file length: 97 lines.
