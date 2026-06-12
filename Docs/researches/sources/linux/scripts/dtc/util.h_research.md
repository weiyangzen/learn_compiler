# Research: sources/linux/scripts/dtc/util.h

## Purpose
`util.h` is the shared utility interface for dtc users. It defines compiler attributes, fatal error handling, allocation wrappers, string/file/data helper prototypes, and CLI usage macros used consistently across dtc command-line tools.

## Important APIs/data structures
- `PRINTF()` and `NORETURN` abstract compiler attributes.
- `die()` prints `FATAL ERROR:` and exits.
- `xmalloc()` and `xrealloc()` are inline fatal allocation wrappers.
- Public prototypes cover string duplication, formatted allocation, path joining, FDT file I/O, type decoding, data printing, version output, and usage output.
- `USAGE_COMMON_*`, `usage(errmsg)`, and `util_getopt_long()` standardize option declarations.

## Control flow
The header has no complex runtime control flow. Its inline functions fail fast on allocation or fatal errors, and its macros expand into standard `getopt_long()` and switch-case handling for help/version/common unknown-option behavior.

## Dependencies
It includes standard headers for allocation, variadic arguments, booleans, and getopt. The implementation dependencies live in `util.c`; users must provide matching `usage_*` variables when using the `usage()` macro.

## Integration points
Every dtc utility that wants common parsing or reporting includes this header. It bridges applet-local option tables with the shared `util_usage()` implementation and gives dtc code a uniform allocation/error style.

## Risks
The fatal allocation policy is unsuitable for libraries that need recoverable errors. The macros assume local variable names (`argc`, `argv`, `usage_*`) and can be opaque if used outside the established dtc applet pattern.

## Test/build signals
Compile warnings are important because the format attributes catch mismatched printf-style arguments. CLI tools using `USAGE_COMMON_*` should show consistent `-h` and `-V` behavior.
