# Research: sources/gcc/zlib/old/Makefile.emx

## Purpose
This makefile builds zlib under the emx/rsxnt environment, producing a static archive `zlib.a` and two test executables, `example.exe` and `minigzip.exe`. It also defines a small smoke-test workflow intended to validate both buffer compression and gzip stream handling.

## Important APIs/Data Structures
The important interfaces are make variables such as `CC=gcc -Zwin32`, `CFLAGS`, `AR`, `LDLIBS`, `OBJS`, and `TEST_OBJS`. Build rules center on `zlib.a`, pattern rules for `%.o` and `%.exe`, the `all` target for test binaries, and the `test` target that runs `example` and a `minigzip | minigzip -d` pipeline.

## Control Flow
The build compiles each `.c` into `.o` with dependency generation enabled by `-MMD`, archives the library from the core zlib object set, and links the two sample programs against `-L. -lzlib`. The `test` target executes the example binary and pipes text through `minigzip` then its decompression mode to confirm round-trip correctness. Cleanup removes generated dependency, object, executable, archive, and temporary gzip files.

## Dependencies
This file depends on GCC configured for the emx/rsxnt environment, an `ar` implementation, and command-shell utilities compatible with `copy`, `del`, and the current shell’s execution model. The object list shows that this port predates the split gzlib/gzclose/gzread/gzwrite organization in some newer build files, but it still expects the current core zlib C files to exist.

## Integration Points
The makefile exposes the canonical zlib library and sample executables in a Windows-like environment while still following traditional Unix-ish archive naming. Its test binaries directly exercise `test/example.c` and `test/minigzip.c`, making it part of zlib’s cross-platform validation story rather than a standalone platform integration layer.

## Risks
The file hardcodes `copy /Y` and `del`, so portability depends on the user’s command shell matching those expectations. It also links against `-lzlib`, which assumes the locally built archive name and linker behavior align. Since this is in `old/`, there is a maintenance risk that the object list or flags may no longer match newer zlib source layouts or compiler diagnostics.

## Test/Build Signals
Primary build signals are successful generation of `zlib.a`, `example.exe`, and `minigzip.exe`. Primary runtime signals are `./example` exiting cleanly and the `echo hello world | .\\minigzip | .\\minigzip -d` pipeline reproducing the original text without failure.
