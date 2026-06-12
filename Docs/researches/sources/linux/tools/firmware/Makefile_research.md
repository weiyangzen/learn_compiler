# Research: sources/linux/tools/firmware/Makefile

## Purpose

`Makefile` builds the `ihex2fw` firmware conversion utility.

## Important APIs and Data Structures

- `CFLAGS = -Wall -Wextra -g` enables warnings and debug information.
- `all` depends on `ihex2fw`.
- The pattern rule `%: %.c` compiles a same-named C source into an executable.
- `clean` removes `ihex2fw`.

## Control Flow

The default build invokes the pattern rule for `ihex2fw.c`. `clean` uses `$(RM)` to remove the generated program.

## Dependencies

The build depends on a C compiler through `$(CC)` and the C library headers used by `ihex2fw.c`.

## Integration Points

This is a standalone tools Makefile for firmware preprocessing. The generated `ihex2fw` binary produces the binary firmware record format consumed by Linux firmware loading paths.

## Risks

The generic pattern rule may build any same-named `.c` target in the directory, which is simple but less explicit than per-target rules. No install target is provided in this file.

## Test and Build Signals

A successful `make -C sources/linux/tools/firmware` produces `ihex2fw` with warning flags active. `make clean` removes the binary.
