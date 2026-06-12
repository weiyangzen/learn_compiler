# Research: sources/linux/tools/testing/selftests/nolibc/nolibc-test-ignore-errno.c

## Purpose
Checks that nolibc headers compile when `NOLIBC_IGNORE_ERRNO` is defined, a mode where nolibc avoids exposing or depending on the usual errno storage behavior.

## Important APIs/Data Structures
The file defines `NOLIBC_IGNORE_ERRNO` before including `<stdlib.h>`. There are no functions or data structures; the compilation itself is the test.

## Control Flow
There is no runtime control flow. The compiler preprocesses the macro, includes nolibc's stdlib surface, and fails the build if the errno-ignore configuration breaks header compilation.

## Dependencies
Depends on the nolibc sysroot/header selection performed by the nolibc Makefile and on `<stdlib.h>` pulling enough nolibc internals to exercise the configuration.

## Integration Points
This source is part of the nolibc test source set and validates a configuration knob used by code that wants nolibc without errno state.

## Risks
Because it is compile-only and includes only `<stdlib.h>`, it catches header incompatibilities but not runtime behavior. Its coverage depends on what `<stdlib.h>` transitively includes in the current nolibc version.

## Test/Build Signals
The signal is successful compilation as part of `nolibc-test`; a failure appears as a compiler error before any runtime selftest output exists.
