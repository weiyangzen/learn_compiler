# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_sysfs.c

## Purpose
Tests memory-mapping the vmlinux BTF sysfs file and enforces the expected mmap protection constraints.

## Important APIs/data structures
Uses `stat`, `open`, `mmap`, `mprotect`, `munmap`, `btf__new_split`, page-size rounding, and `struct stat`.

## Control flow
`test_btf_mmap_sysfs()` stats and opens a sysfs BTF path, verifies writable private mmap fails, shared read mmap fails, oversized mmap fails, read-only private mmap succeeds, writable/executable `mprotect` fails, padding up to the rounded page end is zero, and the mapped bytes parse as BTF. `test_btf_sysfs()` applies this to `/sys/kernel/btf/vmlinux`.

## Dependencies
Depends on `/sys/kernel/btf/vmlinux`, sysfs mmap behavior, page-size reporting, and libbpf BTF parsing.

## Integration points
Validates user-space mmap access constraints for kernel-provided BTF files, which is important for loaders and tools that mmap BTF for efficiency.

## Risks
Environment may lack vmlinux BTF or sysfs mmap behavior may differ. The cleanup currently unmaps using `btf_size`, while the successful mapping length is rounded to `end`.

## Test/build signals
Pass signals are expected failures for invalid mmap/protection modes, successful read-only private mmap, zeroed page padding, successful `btf__new_split` parse, and clean close/unmap.
