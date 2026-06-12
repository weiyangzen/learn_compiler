# Research: sources/gcc/libgcobol/posix/bin/Makefile

## Purpose
This makefile is a developer utility for generating COBOL POSIX user-defined function bindings from Unix man pages. It glues together `man`, `col`, the AWK scraper, and the Python `udf-gen` generator to produce `.scr` intermediates and `.cbl` output files.

## Important APIs/data structures
- Variables:
  - `ROOT = $(shell git rev-parse --show-toplevel)` anchors tool paths to the repository root.
  - `SCRAPE` points to `scrape.awk`.
  - `UDF.GEN` points to `udf-gen`.
- Targets:
  - `posix-funcs` iterates over `FUNCS` and produces both `.scr` and `.cbl` for each requested function.
  - `posix-$(FUNC).cbl` and `posix-mkdir.cbl` generate a single binding directly from `man 2 ...`.
  - `posix-stat-many.scr` demonstrates scraping only.
  - `%.cbl : %.scr` converts an existing scrape file into COBOL.

## Control flow
Generation starts with either `FUNCS` or `FUNC` provided by the user. `man 2` emits manual text, `col -b` strips backspace formatting, `scrape.awk` narrows the input to synopsis-like declaration lines, and `udf-gen` parses those declarations into COBOL function definitions. Output is written to temporary `~` files and atomically moved into place.

## Dependencies
- External tools: `git`, `man`, `col`, `make`, AWK, Python 3, and the `pycparser`-based `udf-gen` script.
- Depends on the listed repository-local generator scripts under `libgcobol/posix/bin`.
- Uses `CPPFLAGS` for additional generator preprocessor arguments in the pattern rule.

## Integration points
- Produces COBOL UDF source consumed by the POSIX UDF area of `libgcobol`.
- Serves as the reproducible path for refreshing bindings when system interfaces or repository conventions change.
- Interacts with `sources/gcc/libgcobol/posix/bin/scrape.awk` and `sources/gcc/libgcobol/posix/bin/udf-gen`.

## Risks
- Output is host-manpage-dependent; different platforms, manpage versions, or formatting can change generated bindings.
- The makefile assumes Linux-style section 2 manuals and may fail or generate incomplete bindings elsewhere.
- `udf-gen` intentionally does not support all C signatures, especially struct-heavy APIs such as `stat(2)`.

## Test/build signals
- Successful target execution indicates the host toolchain and local scripts are wired correctly.
- The `test -s $^` guard in the pattern rule catches empty scrape files before generation.
- Useful validation is generated COBOL compiling cleanly and passing the POSIX test makefile under `posix/t`.
