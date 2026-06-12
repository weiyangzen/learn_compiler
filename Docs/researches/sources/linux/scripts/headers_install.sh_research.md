# Research: sources/linux/scripts/headers_install.sh

## Purpose
This shell script transforms kernel UAPI header input into an installed userspace header by stripping kernel-only constructs, rewriting compiler keywords, checking license annotations, and rejecting leaked `CONFIG_*` references.

## Important APIs/Data Structures
Inputs are `INFILE` and `OUTFILE`; `TMPFILE` is the intermediate path. The main transformations are sed expressions removing address-space annotations, removing `linux/compiler.h`, converting `__packed`, wrapping `inline`, `asm`, and `volatile`, and normalizing `_UAPI` guards.

## Control Flow
The script validates argument count, sets a cleanup trap, checks GPL SPDX lines for `WITH Linux-syscall-note`, runs sed into the temp file, runs `scripts/unifdef -U__KERNEL__ -D__EXPORTED_HEADERS__`, then scans the output with sed logic that strips C comments and detects `CONFIG_*` tokens. Any leaked config token fails the install.

## Dependencies
It depends on POSIX shell, sed with extended regex support, `scripts/unifdef`, and readable/writable header paths.

## Integration Points
Kbuild header-install targets invoke it for each exported UAPI header. The output is used by userspace build environments.

## Risks
Regex transformations are intentionally narrow and can miss unusual syntax. The trap removes the output on error. SPDX and `CONFIG_*` checks can reject headers that were previously accepted.

## Test/Build Signals
Signals are generated output headers, no missing syscall-note errors, `unifdef` status not greater than 1, and no `CONFIG_*` leak diagnostics.
