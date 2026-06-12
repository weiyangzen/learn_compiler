# Research: sources/linux/scripts/as-version.sh

## Purpose
`as-version.sh` identifies the assembler used by the configured compiler and enforces the minimum GNU assembler version.

## Important APIs/data structures
It defines `get_canonical_version()` to convert `x.y.z` strings to numeric form and `check_integrated_as()` to short-circuit Clang integrated assembler detection by returning `LLVM 0`.

## Control flow
The script checks for `-fintegrated-as`, otherwise invokes the compiler with `-Wa,--version`, parses the first output line, recognizes GNU assembler, reads the minimum binutils version from `min-tool-version.sh`, strips distro package suffixes, compares canonical versions, and prints `<name> <version>` on success.

## Dependencies
It depends on `/bin/sh`, the compiler command passed as arguments, GNU assembler version output, and `scripts/min-tool-version.sh`.

## Integration points
`Kconfig.include` and the top-level build use this script to populate assembler name/version variables and reject unsupported toolchains early.

## Risks
Unknown assembler output causes a hard failure. Integrated assembler version is treated as already covered by Clang version checks, so mismatches must be handled elsewhere.

## Test/build signals
Running with Clang integrated assembler should print `LLVM 0`; running with GNU assembler should print `GNU <canonical-version>` or a clear too-old error.
