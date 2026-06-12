# Research: sources/gcc/libiberty/getpwd.c

## Purpose
Returns the current working directory with result caching, aiming to avoid repeated expensive directory resolution.

## Important APIs/Data Structures
Exports `getpwd(void)`. Internal state is just static cached pointers and, on Unix-like systems, a cached `failure_errno`.

## Control Flow
On non-VMS/non-native-Windows hosts it first tries `PWD` from the environment, validating it by comparing `stat` results for `PWD` and `"."`; failing that, it repeatedly allocates larger buffers and calls `getcwd`. The successful result is cached permanently under the assumption that the process does not later call `chdir`.

## Dependencies
Depends on `getcwd`, `stat`, environment access, `libiberty.h` allocation helpers, and many platform headers. A simpler one-shot branch is used for VMS and native Windows.

## Integration Points
This helper trades strict freshness for speed and stable presentation, which is useful in tools that query the working directory often but never change it.

## Risks
The cache becomes stale if the process changes directory after the first successful call. Error caching also means transient failures can persist across later calls.

## Test/Build Signals
There are no local tests. Useful validation should cover `PWD` correctness checks, buffer growth on long paths, and stale-cache behavior when `chdir` occurs.
