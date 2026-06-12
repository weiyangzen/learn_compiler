# Research: sources/linux/arch/arm/tools/syscallnr.sh

## Purpose
This shell script generates `unistd-nr.h`, specifically the ARM value of `__NR_syscalls`, from a syscall table. It computes a padded upper bound rather than just the last syscall number.

## Important APIs/data structures
- Inputs: `in="$1"` syscall table, `out="$2"` output header.
- `fileguard`: synthesized include guard based on the output file name.
- Pipeline:
  - `grep -E "^[0-9A-Fa-fXx]+[[:space:]]+" "$in"`
  - `sort -n | tail -n1`
- Generated macro: `#define __NR_syscalls <nr>`.

## Control flow
- Builds an include guard from the output path.
- Filters the syscall table to numeric entries, sorts them, and keeps the highest-numbered line.
- Reads that final line in a loop, increments the syscall number, then repeatedly increases an alignment unit by factors of four while the incremented number exceeds `256 * align`.
- Rounds the count up to the selected alignment and emits a comment plus `__NR_syscalls`.
- Wraps the result in the generated header guard.

## Dependencies
- Standard POSIX shell utilities: `basename`, `sed`, `grep`, `sort`, `tail`.
- Assumes the syscall table format contains fields `nr abi name entry`.

## Integration points
- Invoked by `arch/arm/tools/Makefile` to produce `arch/arm/include/generated/asm/unistd-nr.h`.
- Feeds kernel code that needs the total syscall-table size rather than per-syscall constants.

## Risks
- The script only considers the maximum numeric syscall line; sparse or specially formatted tables could produce surprising alignment results if the input format changes.
- Alignment behavior is ARM-specific and tied to syscall table padding expectations; accidental edits can silently desynchronize generated constants from assembly tables.

## Test/build signals
- The generated header should define a single `__NR_syscalls` value with a descriptive alignment comment.
- A mismatch between this value and generated syscall tables would likely surface as build or runtime syscall dispatch issues.
