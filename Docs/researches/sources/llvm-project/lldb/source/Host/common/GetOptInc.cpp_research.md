# Research: sources/llvm-project/lldb/source/Host/common/GetOptInc.cpp

## Purpose
`GetOptInc.cpp` provides replacement implementations of `getopt`, `getopt_long`, and `getopt_long_only` when the platform configuration asks LLDB to replace missing or incompatible system getopt APIs.

## Important APIs and Data Structures
When enabled by `REPLACE_GETOPT`, it defines global getopt variables `opterr`, `optind`, `optopt`, `optreset`, and `optarg`. Static helpers include `getopt_internal`, `parse_long_options`, `permute_args`, and `gcd`. Public replacement symbols are conditionally emitted for `getopt`, `getopt_long`, and `getopt_long_only`.

## Control Flow
`getopt_internal` maintains the current scan pointer in static `place`, handles POSIXLY_CORRECT and leading `+`/`-` option-string behavior, optionally permutes non-options to the end, detects `--`, parses long options when applicable, and parses short options including required or optional arguments. `parse_long_options` supports exact and unique-prefix matches, `--opt=value`, missing-argument handling, `flag` assignment, and GNU-style `-W` long-option dispatch. `permute_args` uses cycle rotation based on greatest common divisor to preserve ordering of option and non-option blocks.

## Dependencies
The file includes `lldb/Host/common/GetOptInc.h` and standard C headers. It expects `struct option`, `no_argument`, `required_argument`, and `optional_argument` definitions from the included host getopt compatibility header.

## Integration Points
`OptionParser.cpp` wraps getopt access for LLDB. This replacement file is selected at build time on hosts where LLDB cannot rely on the system implementation, giving the rest of LLDB a consistent `getopt_long_only` surface.

## Risks
The implementation uses global and static parser state, so it must be serialized by callers when used in multi-threaded contexts. Diagnostics are effectively disabled through a local `warnx` macro that calls an empty function. Argument permutation mutates `argv` despite receiving `char *const *`, using `const_cast`. Compatibility with system getopt edge cases depends on the enabled replacement macros.

## Test/Build Signals
Build signals are the `REPLACE_GETOPT*` macros. Tests should cover short options, long options, ambiguous prefixes, optional and required arguments, `--`, POSIXLY_CORRECT, leading `+`/`-` optstrings, `getopt_long_only`, `-W`, and parser reset through `optreset` or `optind`.
