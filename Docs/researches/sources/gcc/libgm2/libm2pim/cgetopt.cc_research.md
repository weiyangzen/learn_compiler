# Research: sources/gcc/libgm2/libm2pim/cgetopt.cc

## Purpose
This file exposes the C `getopt` family to GNU Modula-2 and embeds a fallback long-option parser when the target libc does not provide `getopt_long` or `getopt_long_only`. It also provides a Modula-2-friendly builder for the `struct option` arrays required by long-option parsing.

## Important APIs/Data Structures
The core data structure is `cgetopt_Options`, which owns a dynamically sized `struct option *cinfo` array plus an `empty_slot` count. Exported constructor/destructor APIs are `InitOptions`, `KillOptions`, `SetOption`, and `GetLongOptionArray`. The runtime query state mirrors libc globals through exported symbols `optarg`, `optind`, `opterr`, and `optopt`. Parsing entry points are `getopt`, `getopt_long`, and `getopt_long_only`. In the fallback implementation, state is kept in static variables such as `cgetopt_optarg`, `cgetopt_optind`, `cgetopt_optopt`, `first_nonopt`, `last_nonopt`, `ordering`, and `nextchar`.

## Control Flow
`InitOptions` allocates a minimal `cgetopt_Options` object and one `struct option` slot. `SetOption` grows that array with `realloc` when needed and writes `name`, `has_arg`, `flag`, and `val` into the requested slot. The exported parser wrappers then either call the system/libiberty implementations or, when long-option support is missing, route through the embedded GNU-style parser. After each parse call, the wrapper copies the parser's option-state variables into the exported gm2-visible globals so Modula-2 code can inspect them. The fallback parser itself follows classic GNU `getopt` behavior: initialize ordering from `POSIXLY_CORRECT` and the option string, permute non-option arguments when requested, scan long or short options, and update `optind`/`optarg` across repeated calls.

## Dependencies
The file depends on `<unistd.h>`, `<stdlib.h>`, `<getopt.h>`, `<stdio.h>`, `config.h`, and `m2rts.h`. It also references `libiberty_getopt_long` and `libiberty_getopt_long_only` for toolchain-provided long-option support when libc does not supply it. The embedded parser pulls in string/memory helpers conditionally based on the platform macros.

## Integration Points
This module bridges Modula-2 option-processing code to the host C runtime's parsing conventions, including in-place `argv` permutation and `struct option` layouts. It integrates with libm2pim through constructor registration and with surrounding tools by preserving the standard getopt state model. Because `GetLongOptionArray` returns the raw `struct option *`, upstream Modula-2 code can pass that pointer back into the exported parser wrappers without copying.

## Risks
The fallback parser mutates `argv` in place, which is correct for GNU `getopt` semantics but can surprise callers expecting a read-only argument vector. `InitOptions` allocates only one option slot and does not visibly initialize a terminating all-zero sentinel, so correct termination depends on how callers populate the array. `SetOption` does not check `malloc`/`realloc` failures before dereferencing the result. The file also carries a large copy of parsing logic, which raises maintenance and divergence risk relative to upstream `getopt` behavior on edge cases.

## Test/Build Signals
Build-time behavior depends on feature macros `HAVE_GETOPT_LONG_ONLY` and `HAVE_GETOPT_LONG`, which select between system/libiberty paths and the embedded parser. Useful validation would cover short options, required and optional arguments, long-option abbreviations, non-option permutation, and the exported `optarg`/`optind` state after each call. The source itself contains no direct tests; successful module registration and clean compilation of either the native or fallback parser path are the file-local signals.
