# Research: sources/gcc/libgo/go/os/dir_gccgo_c.c

## Purpose
This file maps native `struct dirent` type tags into the compact file-kind codes expected by Go's `os` package under gccgo. It isolates platform-specific directory-entry details behind a small exported function.

## Important APIs/Data Structures
The key API is `direntType(struct dirent *p)`, exported as `os.direntType`. The relevant data structure is `struct dirent`, especially its optional `d_type` field and constants like `DT_DIR`, `DT_REG`, `DT_LNK`, and others.

## Control Flow
If `HAVE_STRUCT_DIRENT_D_TYPE` is not available, the function returns `'U'` for unknown. Otherwise it switches on `p->d_type` and returns one-letter codes such as `'D'` for directory, `'R'` for regular file, `'L'` for symlink, and `'U'` as the default fallback.

## Dependencies
The file depends on `<dirent.h>`, `runtime.h`, platform feature macros, and the operating system's definition of `struct dirent`. It also depends on gccgo symbol naming conventions.

## Integration Points
Go's directory-reading code can call this function to classify entries without duplicating C ABI details in Go. It is part of the filesystem boundary where libc directory metadata is normalized into Go's internal representation.

## Risks
Many filesystems report `DT_UNKNOWN`, and some platforms omit `d_type` entirely, so callers must be prepared for `'U'` and possibly perform additional `stat` calls. Incorrect type-code mapping would surface as misclassified directory entries in user-visible APIs.

## Test/Build Signals
The heavy use of feature macros is the main build signal, showing the function is meant to compile across libc variants. The small switch-based normalization logic clearly marks it as a portability shim rather than a general directory API.
