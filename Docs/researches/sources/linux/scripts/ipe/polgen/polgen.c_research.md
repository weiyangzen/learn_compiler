# Research: sources/linux/scripts/ipe/polgen/polgen.c

## Purpose
This host utility converts an optional IPE policy text file into a generated C source file defining `const char *const ipe_boot_policy`.

## Important APIs/Data Structures
Functions are `usage()`, `policy_to_buffer()`, `write_boot_policy()`, and `main()`. `policy_to_buffer()` reads a whole policy file into a heap buffer and length. `write_boot_policy()` emits a C file with include, extern declaration, and either `NULL` or an escaped multiline string literal.

## Control Flow
`main()` requires an output path and optionally accepts a policy path. If policy input is present it reads it into memory, then writes the output C file. String writing escapes double quotes, backslashes, tabs, question marks, and turns newlines into split C string lines.

## Dependencies
It depends on libc file I/O, allocation, `errno`, and generated consumers expecting `<linux/stddef.h>` and the `ipe_boot_policy` symbol.

## Integration Points
Kbuild uses the generated C source to compile a built-in boot policy for the Integrity Policy Enforcement subsystem.

## Risks
`ftell()`/`fseek()` assume regular files. Allocation size exactly equals file size and empty policies produce `NULL`. Error returns are sometimes `errno` and sometimes `-1`, so diagnostics are generic.

## Test/Build Signals
Signals are generated C output with valid escaping, `NULL` output when no policy is provided, nonzero return with `perror` text on read/write failures, and successful downstream compilation.
