# Research: sources/linux/scripts/gfp-translate

## Purpose
This shell helper translates a numeric GFP allocation mask into named `___GFP_*` bit flags by compiling a small C program against a selected kernel source tree.

## Important APIs/Data Structures
Shell state includes `SOURCE`, `GFPMASK`, and `TMPFILE`. The generated C program includes `generated/autoconf.h` and `linux/gfp_types.h`, constructs a `masks[]` array indexed by `___GFP_*_BIT`, and prints set bits with either the known flag name or `*** INVALID ***`.

## Control Flow
The script parses `--source`, `-h`, and a mask argument. It guesses a source tree from `/usr/src/linux` or the current directory, validates `Makefile`, creates a temporary C file, emits C source using extracted bit names from `include/linux/gfp_types.h`, compiles with `${CC:-gcc}`, executes the binary, and removes temporary files.

## Dependencies
It depends on bash, `mktemp`, `sed`, a host C compiler, readable kernel generated headers, and source headers. It requires a configured or at least generated-header-ready kernel tree.

## Integration Points
This is a diagnostic script for developers interpreting GFP flags from logs, traces, or debug output. It uses the target tree's actual generated definitions rather than a hard-coded table.

## Risks
The mask expression is embedded directly into generated C, so it assumes trusted developer input. Missing generated headers or incompatible compiler include paths break translation. Header syntax changes can break the `sed` extraction.

## Test/Build Signals
Signals are printed source and mask lines, successful temporary C compilation, decoded bit rows, and cleanup of temporary files. Failure paths report missing source tree, missing mask, or compiler errors.
