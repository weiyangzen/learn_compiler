# Research: sources/gcc/libiberty/choose-temp.c

## Purpose
This file implements `choose_temp_base`, an older helper that picks a temporary filename prefix by combining a temporary directory choice with a `mktemp` pattern. The source comments explicitly mark it as backward-compatibility functionality rather than the preferred modern path.

## Important APIs/data structures
- `choose_temp_base(void)` is the exported function.
- `TEMP_FILE` is the six-`X` template suffix required by `mktemp`.
- The implementation uses `choose_tmpdir()` and `XNEWVEC(char, ...)`, both supplied through `libiberty.h`.

## Control flow
The function asks `choose_tmpdir()` for a base directory, computes the combined length of that directory and `TEMP_FILE`, allocates a result buffer, concatenates the pieces with `strcpy`, and passes the template to `mktemp`. If `mktemp` reports failure, the process aborts. On success, it returns the allocated filename string.

## Dependencies
- Uses `config.h` feature guards plus standard headers for strings and process APIs.
- Depends on `libiberty.h` for `choose_tmpdir` and `XNEWVEC`.
- Relies on host `mktemp`, `abort`, `strlen`, and `strcpy`.

## Integration points
- `Makefile.in` treats `choose-temp.o` as a `REQUIRED_OFILES` member, so the compatibility helper is always archived.
- It sits near the more modern `make-temp-file` functionality in the source inventory, suggesting downstream code may still call this older API even if newer helpers exist.

## Risks
- `mktemp` is historically insecure because it only generates a name, not an opened file; the comments already discourage new use.
- Failure handling uses `abort`, so callers cannot recover.
- Correctness assumes `choose_tmpdir()` returns a path form suitable for direct concatenation with the template.

## Test/build signals
- `Makefile.in` includes `choose-temp.o` in `REQUIRED_OFILES` and has a specific dependency rule.
- The deprecation note in the source is itself a maintenance signal: the function remains supported because consumers still exist, not because it is preferred.
