# Research: sources/llvm-project/llvm/lib/Support/AutoConvert.cpp

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/AutoConvert.cpp`
- Purpose: z/OS-only helpers for automatic ASCII/EBCDIC conversion and file tagging.
- Important symbols: `disablezOSAutoConversion`, `restorezOSStdHandleAutoConversion`, `enablezOSAutoConversion`, `setzOSFileTag`, `getzOSFileTag`, `needzOSConversion`, and `copyFileTagAttributes`. `savedStdHandleAutoConversionMode` caches original stdin/stdout/stderr conversion state.
- Dependencies/configuration: compiled only under `__MVS__`; depends on z/OS `fcntl` conversion/tagging structures and constants plus POSIX headers.
- Integration role: platform adaptation for I/O on z/OS, especially when source/filesystem encodings require automatic conversion or preserved file tags.
- Risks: uses global mutable state for std-handle restoration; assumes ISO8859-1 can stand in for UTF-8 in some comments/logic; ignores `ENOSYS` for unsupported file tags by design. Behavior differs for std handles vs regular files.
- Study notes: the conversion query/update flow in `enablezOSAutoConversion` is the main logic; the rest is mostly tag plumbing and policy decisions.
