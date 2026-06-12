# Research: sources/gcc/libgm2/libm2pim/wrapc.cc

## Purpose
This file collects miscellaneous C library wrappers that do not justify their own module: time formatting, file metadata queries, passwd lookups, random-number access, floating-point classification, and a few exported constant values.

## Important APIs/Data Structures
The exported APIs are `strtime`, `filesize`, `filemtime`, `fileinode`, `getrand`, `getusername`, `getnameuidgid`, `signbit`, `signbitl`, `signbitf`, `isfinite`, `isfinitel`, `isfinitef`, `isnan`, `isnanf`, `isnanl`, `SeekSet`, `SeekEnd`, `ReadOnly`, and `WriteOnly`. The file uses standard C structs like `struct stat` and `struct passwd` but does not define any custom runtime structures.

## Control Flow
Each wrapper is mostly a single libc call plus light post-processing. `strtime` calls `time` and `ctime`, then truncates the returned static string at index 24. `filesize`, `filemtime`, and `fileinode` call `fstat` and split wide values into `low`/`high` outputs when needed. `getusername` and `getnameuidgid` query the passwd database. The floating-point helpers either delegate to `signbit*`/`fpclassify` macros or fall back to simple checks like `x != x` for NaN detection. `SeekSet`, `SeekEnd`, `ReadOnly`, and `WriteOnly` simply expose libc constant values.

## Dependencies
The file depends on `config.h`, `m2rts.h`, and a broad set of system headers: math, stdlib, unistd, sys/stat, stdio, sys/types, time, fcntl, and optionally `<pwd.h>`. Most functionality is compile-time gated by the presence of those headers and associated feature macros.

## Integration Points
This module acts as a general-purpose support layer for higher-level gm2 modules that need host file metadata, user identity, random numbers, floating-point classification, or standard file-position/open-mode constants. Registration through `m2pim_M2RTS_RegisterModule("wrapc", ...)` integrates it into the libm2pim runtime.

## Risks
Several wrappers assume happy-path libc behavior. `getrand` performs `rand() % n` with no protection against `n <= 0`, so division-by-zero and modulo bias are both possible. `strtime` mutates the static buffer returned by `ctime` and assumes the string is at least 25 characters long. `getusername` dereferences `getpwuid(getuid())` without a null check, and file metadata helpers can silently truncate large `off_t` or inode values into the split `unsigned int` outputs. The floating-point wrappers also depend on macro availability and may degrade to simpler behavior on some targets.

## Test/Build Signals
Build success is mostly a function of header/configuration availability. Runtime validation would need to cover large files, missing passwd entries, NaN/infinity classification, and the exported constants matching the platform's libc values. The source contains no direct tests; successful constructor registration and linkage into libm2pim are the file-local signals.
