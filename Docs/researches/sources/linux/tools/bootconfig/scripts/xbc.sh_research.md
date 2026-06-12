# Research: sources/linux/tools/bootconfig/scripts/xbc.sh

## Purpose
This shell library provides minimal query helpers for bootconfig files. It normalizes a bootconfig into list format with `bootconfig -l` and lets other scripts read keys, values, branches, and subkeys with simple shell functions.

## Important APIs/Data Structures
The central state is `XBC_TMPFILE`, a temporary list-format bootconfig dump. `BOOTCONFIG` resolves to a local `../bootconfig` binary or a `PATH` lookup. Public helpers are `xbc_init`, `xbc_cleanup`, `xbc_get_val`, `xbc_has_key`, `xbc_has_branch`, and `xbc_subkeys`.

## Control Flow
`xbc_init()` removes any prior temp file, creates a new one, installs an exit/term trap, and runs `$BOOTCONFIG -l` into the temp file. Query functions then use `grep`, `cut`, `sed`, `xargs`, and `uniq` over that file.

## Dependencies
It depends on a working `bootconfig` command and standard shell utilities. The parsed list format must be `key = value` with dotted keys. `xbc_get_val` assumes quoted array output can be transformed with the current `sed` expressions.

## Integration Points
`bconf2ftrace.sh` sources this library to map bootconfig keys to tracefs commands. Any other bootconfig shell tooling can reuse the same helpers after calling `xbc_init`.

## Risks
The key lookups use unescaped grep patterns, so regex metacharacters in keys or caller-supplied patterns can affect matching. Value parsing is not a full bootconfig parser and may struggle with unusual quoting or embedded whitespace. The error message for missing `bootconfig` contains a typo but still exits.

## Test/Build Signals
The basic signal is sourcing the script, calling `xbc_init sample.bconf`, and verifying `xbc_has_key`, `xbc_get_val`, and `xbc_subkeys` against known bootconfig samples. It is indirectly tested when `bconf2ftrace.sh` consumes real configs.
