# Research: sources/linux/tools/perf/trace/beauty/clone.sh

## Purpose
This generator script extracts `CLONE_*` flag definitions from a Linux UAPI `sched.h` and emits a C string array for perf trace clone flag formatting.

## Important APIs/data structures
The output is `static const char *clone_flags[]`. Array indexes are computed either as `ilog2(hex_value) + 1` for hex bit flags or as `<shift> + 1` for `1ULL << n` definitions.

## Control flow
The script chooses a UAPI Linux include directory from its optional argument or a default tools path. It greps `sched.h` twice: once for hexadecimal `CLONE_*` definitions and once for `1ULL << n` definitions. Each match is transformed with `sed` and formatted with `xargs printf` into array initializers.

## Dependencies
It depends on POSIX shell, `grep`, `sed -r`, `xargs`, and the UAPI `sched.h` header. The generated output also depends on the including C file having `ilog2()` available.

## Integration points
The generated array is included inside `clone.c`, where `DEFINE_STRARRAY(clone_flags, "CLONE_")` turns it into a flag formatter table.

## Risks
Regexes can miss definitions that use expressions, aliases, lowercase suffixes, or nonstandard formatting. Duplicate or reused flag values could produce duplicate array indexes. The script assumes one-bit flags.

## Test/build signals
Generation success produces syntactically valid array initializers. Build success of `clone.c` confirms the generated table works with `ilog2()`. Runtime signal is symbolic clone flag output in `perf trace`.
