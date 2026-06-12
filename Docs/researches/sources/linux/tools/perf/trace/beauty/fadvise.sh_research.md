# Research: sources/linux/tools/perf/trace/beauty/fadvise.sh

## Purpose
This script generates a string table for `POSIX_FADV_*` advice values used by perf trace when formatting fadvise syscall arguments.

## Important APIs/data structures
The output is `static const char *fadvise_advices[]`, indexed by numeric advice value and containing names without the `POSIX_FADV_` prefix.

## Control flow
The script chooses a Linux UAPI header directory, greps `fadvise.h` for decimal `POSIX_FADV_*` definitions, extracts numeric value and suffix name, sorts entries, formats array initializers, and filters out s390-specific conflicting values for `DONTNEED` and `NOREUSE` at indexes 6 and 7.

## Dependencies
It depends on POSIX shell tools, `grep`, `sed`, `sort`, `xargs`, and a UAPI `fadvise.h`. The generated output is consumed by perf trace beauty code outside this file.

## Integration points
The generated array provides symbolic names for fadvise advice arguments in syscall formatters.

## Risks
The script contains an acknowledged architecture hack for s390 value differences, so cross-architecture trace decoding can be imperfect. Regex parsing only handles simple decimal definitions.

## Test/build signals
Generation success yields valid C initializers. Runtime signal is fadvise arguments printing symbolic advice names rather than raw integers.
