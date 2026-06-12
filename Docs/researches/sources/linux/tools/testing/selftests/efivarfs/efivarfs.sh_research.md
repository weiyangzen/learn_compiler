# Research: sources/linux/tools/testing/selftests/efivarfs/efivarfs.sh

## Purpose
Main efivarfs functional and race-behavior selftest covering variable create, delete, filename validation, truncation, unlink, and multi-open close ordering.

## Important APIs/Data Structures
`/sys/firmware/efi/efivars`, `printf` EFI attributes, `stat`, `chattr -i`, `rm`, helper binaries `create-read` and `open-unlink`, named pipes with `mknod p`, and root/mount checks.

## Control Flow
The script verifies root and efivarfs mount, then runs isolated subtests. It creates variables with attributes, rejects empty creates, checks read-before-write via helper, deletes variables, deletes by writing only attributes, validates allowed and rejected names, ensures truncation cannot leave a zero-size variable, and coordinates three background shell jobs through FIFOs to validate delayed delete/create semantics when multiple fds are open.

## Dependencies
Requires root, efivarfs mounted at `/sys/firmware/efi/efivars`, EFI variable write support, `chattr`, helper binaries in the current directory, and shell job control features.

## Integration Points
Uses compiled helpers from the efivarfs Makefile and directly targets the efivarfs kernel filesystem ABI.

## Risks
Writes persistent EFI variables; cleanup must clear immutable bits and remove test variables. Firmware quotas or variable write protections can cause environment-dependent failures. FIFO synchronization relies on bash behavior despite the shebang using `/bin/bash`.

## Test/Build Signals
Each subtest prints `[PASS]` or `[FAIL]`; script exits with aggregate `rc`, or kselftest skip code if prerequisites are absent.
