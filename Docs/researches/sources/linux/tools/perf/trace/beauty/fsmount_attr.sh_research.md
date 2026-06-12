# Research: sources/linux/tools/perf/trace/beauty/fsmount_attr.sh

## Purpose
This script generates a bit-indexed C string table for `MOUNT_ATTR_*` flags used by fsmount-related perf trace formatting.

## Important APIs/data structures
The output is `static const char *fsmount_attr_flags[]`, indexed by `ilog2(value) + 1`. It excludes `MOUNT_ATTR_RELATIME` because that flag is zero-valued and must be handled manually by the C formatter.

## Control flow
The script chooses a UAPI Linux include directory, reads `mount.h`, filters `MOUNT_ATTR_` definitions that begin with an alphanumeric suffix, excludes `MOUNT_ATTR_RELATIME`, extracts value/name pairs, and prints C initializers.

## Dependencies
It depends on shell, `grep`, `sed -r`, `xargs`, and `mount.h`. The generated output depends on the including file having `ilog2()`.

## Integration points
The generated array is included by `fsmount.c` and combined with manual atime/relatime handling.

## Risks
The script intentionally avoids double-underscore mask constants such as `MOUNT_ATTR__ATIME`; future naming conventions could require new filters. Zero-valued or mask-valued constants cannot be represented by the bit-indexed array alone.

## Test/build signals
Generation success produces valid initializers. Runtime signal is correct symbolic output for nonzero `MOUNT_ATTR_*` bits, with `RELATIME` handled by `fsmount.c`.
