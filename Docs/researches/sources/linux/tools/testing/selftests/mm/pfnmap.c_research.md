# Research: sources/linux/tools/testing/selftests/mm/pfnmap.c

## Purpose
This harness tests basic VM_PFNMAP behavior for a mapped device-like file, defaulting to `/dev/mem`. It checks that PFNMAP VMAs reject unsupported `madvise()` operations and survive `munmap()`, `mremap()`, and `fork()` cases without breaking access or kernel tracking.

## Important APIs/data structures
The test uses the kselftest fixture `pfnmap` with `addr1`, `size1`, optional `addr2`, and `size2`. `pfnmap_init()` opens the backing file, maps two pages, verifies the VMA with `check_vmflag_pfnmap()`, and confirms readable access through `test_read_access()`. `find_ram_target()` parses `/proc/iomem` to choose a System RAM offset for `/dev/mem`.

## Control flow
`main()` accepts an optional file after `--`, runs `pfnmap_init()`, and then executes fixture tests. Each fixture setup remaps two PFNMAP pages. Individual tests reject selected `madvise()` values with `EINVAL`, split and remap a page after `munmap()`, move the mapping over a reserved destination with `MREMAP_FIXED`, allow shrinking, reject expansion, and fork a child that reads the inherited mapping.

## Dependencies
It depends on `kselftest_harness.h`, `vm_util.h`, `/proc/iomem`, `/dev/mem` or a supplied PFNMAP-capable file, and `linux/mman.h` advice constants. Signal handling with `sigsetjmp()` catches `SIGSEGV` during probing so inaccessible mappings can become skips.

## Integration points
`run_vmtests.sh` invokes it as `./pfnmap` under the `pfnmap` category. It exercises kernel VMA handling around PFNMAP mappings, especially paths shared by device mappings, PAT tracking on x86, `mremap()`, and inherited VMAs after `fork()`.

## Risks
Many systems restrict `/dev/mem`, hide physical addresses in `/proc/iomem`, or lack a suitable PFNMAP file, so the suite can skip before running assertions. The test intentionally expects `mremap()` expansion to fail; a kernel behavior change there would be flagged as suspicious even if technically possible.

## Test/build signals
Build success requires libkselftest harness support and vm utility helpers. Runtime success is a passing fixture suite; skips report missing RAM target, open/mmap failure, non-PFNMAP backing, or unreadable mapped pages. Failures indicate rejected advice semantics, remap behavior, or forked access diverged from expectations.
