# Research: sources/linux/scripts/dtc/libfdt/fdt_strerror.c

## Purpose
`fdt_strerror.c` maps libfdt return values to stable human-readable strings for diagnostics.

## Important APIs/Data Structures
- `fdt_strerror(int errval)` is the public API.
- `struct fdt_errtabent` stores a string for an error number.
- `fdt_errtable[]` is indexed by positive `FDT_ERR_*` values and stores macro names such as `FDT_ERR_NOTFOUND`.

## Control Flow
`fdt_strerror()` treats positive values as valid offsets/lengths, zero as success, and negative values as errors. For a known negative error, it indexes the table by `-errval`; otherwise it returns an unknown-error string.

## Dependencies
- Includes libfdt public/internal headers for error-code definitions.
- The table must stay synchronized with `FDT_ERR_MAX` and error macros in `libfdt.h`.

## Integration Points
- Used by dtc utilities and external libfdt callers to print errors returned by libfdt APIs.
- Complements the convention that libfdt returns negative `FDT_ERR_*` values for failures and non-negative offsets/lengths for success-like values.

## Risks
- Adding a new error macro without extending this table yields `<unknown error>`.
- The function returns static string literals; callers must not try to free or modify them.
- Positive values are not errors, which can surprise generic error-formatting code.

## Test/Build Signals
- Build signal: compiles whenever all referenced `FDT_ERR_*` macros exist.
- Functional signal: `fdt_strerror(0)`, positive offsets, known negative errors, and unknown negative errors return distinct expected strings.
