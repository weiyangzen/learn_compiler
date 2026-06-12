# Research: sources/gcc/zlib/contrib/blast/Makefile

## Purpose
This makefile builds the standalone `blast` test utility for the PKWare DCL decompressor and defines a tiny regression target.

## Important APIs/Data Structures
- Targets: `blast`, `test`, `clean`.
- Build invocation: `cc -DTEST -o blast blast.c`.
- Test pipeline: `blast < test.pk | cmp - test.txt`.

## Control Flow
`make blast` compiles `blast.c` with `TEST` defined, enabling the example `main()` embedded in the source. `make test` depends on that executable and verifies decompression by piping `test.pk` through `blast` and byte-comparing the output against `test.txt`. `make clean` removes the executable and object file.

## Dependencies
- Requires a C compiler available as `cc`.
- Depends on `blast.c`, `blast.h`, `test.pk`, and `test.txt`.
- Uses the external `cmp` utility for verification.

## Integration Points
- Acts as the local developer harness for the `contrib/blast` example code.
- Couples the embedded `TEST` code path in `blast.c` to a reproducible sample stream.

## Risks
- The makefile is intentionally minimal and non-portable: no variables, no install target, and no dependency generation.
- `test.pk` is referenced but not part of the assigned file list, so this file alone does not fully describe the fixture set.
- The `clean` target assumes a specific object name even though the default recipe does not emit `blast.o` separately.

## Test/Build Signals
- Successful compilation of `blast` is the build signal.
- `make test` passing via `cmp` is the documented regression signal.
- The presence of `clean` indicates the expected generated artifacts are only `blast` and optionally `blast.o`.
