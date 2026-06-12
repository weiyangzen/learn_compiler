# Research: sources/gcc/libiberty/make-temp-file.c

## Purpose
Chooses a writable temporary directory and creates unique temporary files with optional prefixes and suffixes.

## Important APIs/Data Structures
Exports `choose_tmpdir`, `make_temp_file_with_prefix`, and `make_temp_file`. Internal state consists of the memoized directory string `memoized_tmpdir`.

## Control Flow
`choose_tmpdir` lazily picks and caches a directory by checking environment variables and standard temp locations, with separate Windows and non-Windows paths. `make_temp_file_with_prefix` builds a template string under that directory, calls `mkstemps` to create the file atomically, closes the returned descriptor, and returns the allocated pathname.

## Dependencies
Depends on `mkstemps`, `libiberty.h` allocation helpers, `access`, `stat`, `close`, `strerror`, and Windows temp-path APIs on native Windows.

## Integration Points
This is a shared utility for code that needs an already-created temp file path rather than just a unique name.

## Risks
Failure handling is intentionally harsh: if `mkstemps` or `close` fails, the code prints to `stderr` and aborts. Directory selection is cached, so environment changes after first use are ignored.

## Test/Build Signals
There are no local tests. Useful coverage should exercise directory selection precedence and file-creation failure paths on both Unix-like and Windows targets.
