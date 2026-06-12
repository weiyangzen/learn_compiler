# Research: sources/linux/tools/include/nolibc/getopt.h

## Purpose

`getopt.h` implements a compact getopt parser for nolibc, adapted from musl. It supports common short-option parsing without the full libc option-processing stack.

## Important APIs and Data Structures

Important symbols are weak `optarg`, weak `optind`, weak `opterr`, weak `optopt`, and `getopt()`. The parser also uses an internal static `__optpos` to track position inside clustered short options.

## Control Flow

`getopt()` resets state when `optind` is zero, skips non-option handling according to leading `-` or `+` in `optstring`, recognizes `--`, advances within clustered options, looks up each option character in `optstring`, and handles required or optional arguments using `:` markers.

## Dependencies

The header includes `nolibc.h` and forward-declares `FILE`, `stderr`, and `fprintf()` so it can emit diagnostics without including the full stdio header here.

## Integration Points

It is included by the nolibc umbrella and supports small command-line tools that expect POSIX-like `getopt()` globals.

## Risks

The implementation intentionally covers a compact subset and does not provide long options. The globals are weak process-wide state, so reentrant or threaded use is outside the intended nolibc scope.

## Test and Build Signals

Signals include clustered option tests, required and optional argument tests, `--` termination, leading `:` error behavior, `opterr` diagnostics, and state reset through `optind = 0`.
