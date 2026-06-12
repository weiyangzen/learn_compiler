# Research: sources/linux/scripts/checksyscalls.sh

## Purpose

`checksyscalls.sh` checks whether the current architecture is missing syscall number definitions compared with the i386 syscall table, while ignoring legacy, architecture-specific, superseded, conditional, or intentionally optional syscalls. It works by generating a temporary C preprocessor input containing ignore macros plus `#warning` directives for missing syscalls, then running the compiler preprocessor supplied on the command line.

The script is designed for build integration rather than direct semantic analysis. Compiler warnings become the visible signal for syscall omissions.

## Important APIs/Data Structures

- CLI contract: `checksyscalls.sh gcc gcc-options`; the script invokes all arguments as the compiler/preprocessor command via `$*`.
- `reference_table`: points to `../arch/x86/entry/syscalls/syscall_32.tbl` relative to the script directory.
- `ignore_list()`: emits C preprocessor definitions for `__IGNORE_<name>` symbols. These cover:
  - old syscalls superseded by `*at`, `*64`, `time64`, or flag-taking variants,
  - MMU-dependent syscalls under `#ifndef CONFIG_MMU`,
  - 32-bit versus 64-bit ABI differences using `BITS_PER_LONG`,
  - i386-only historical syscalls,
  - calls expressible through newer alternatives,
  - conditional `sync_file_range` handling when `__NR_sync_file_range2` exists.
- `syscall_list()`: parses numeric entries from the reference syscall table and emits preprocessor checks:
  - if neither `__NR_<name>` nor `__IGNORE_<name>` is defined, emit `#warning syscall <name> not implemented`.
- Dependency-file hook: if `DEPFILE` is set, appends dependencies on the script and the reference table for fixdep integration.

## Control Flow

The script runs with `set -e`, so command failures abort the check.

First, `ignore_list()` emits a C fragment with required kernel headers and many `#define __IGNORE_*` entries. Next, `syscall_list()` greps syscall table rows beginning with a number, sorts them numerically, reads each row as `nr abi name entry`, and emits a conditional `#warning` block for the syscall name.

The combined generated C is piped into the caller-provided compiler command with fixed options: `-Wno-error -Wno-unused-macros -E -x c -`. This runs the preprocessor only and discards normal output to `/dev/null`; warnings remain the check result.

Finally, if `DEPFILE` is non-empty, the script records itself and the reference syscall table as dependencies.

## Dependencies

- POSIX shell utilities: `dirname`, `cat`, `grep`, `sort`, and shell `read`.
- A compiler/preprocessor command supplied by the caller. The command must understand `-Wno-error`, `-Wno-unused-macros`, `-E`, `-x c`, and input from `-`.
- Kernel headers reachable through the supplied compiler options, especially `<asm/types.h>` and `<asm/unistd.h>`.
- Reference syscall table at `arch/x86/entry/syscalls/syscall_32.tbl`.
- Preprocessor symbols from the target architecture and configuration, such as `__NR_*`, `CONFIG_MMU`, `BITS_PER_LONG`, and `__ARCH_WANT_*`.

## Integration Points

- Architecture builds can invoke this script during syscall header checks to compare target syscall coverage against the i386-derived reference list.
- The generated warnings are consumed by the normal compiler output path, so missing syscalls appear as build warnings rather than a custom report format.
- `DEPFILE` support integrates with kernel dependency tracking so changes to the script or x86 syscall table can retrigger dependent checks.

## Risks

- The reference table is i386-centric; the ignore list must stay current as syscall policy evolves or new syscalls are added.
- Parsing uses simple whitespace fields from `syscall_32.tbl`, so format changes in the table can break or misread entries.
- `$*` executes the complete caller-supplied command string; quoting-sensitive compiler options may behave differently than an array-based invocation.
- Since normal preprocessor output is discarded, diagnostics depend entirely on warnings and compiler behavior.
- Missing include paths or incorrect target config macros can create false missing-syscall warnings or hide real ones.
- `set -e` makes preprocessing failures abort the script, which is appropriate for builds but can obscure whether the failure was due to the syscall check itself or the compiler environment.

## Test/Build Signals

- No `#warning syscall ... not implemented` output means all reference syscalls are either implemented or intentionally ignored for the target preprocessor environment.
- Any emitted syscall warning identifies a candidate missing `__NR_<name>` definition or missing ignore policy.
- Preprocessor command failure is a hard build failure because of `set -e`.
- `DEPFILE` output is a secondary build signal that dependency tracking is active.
