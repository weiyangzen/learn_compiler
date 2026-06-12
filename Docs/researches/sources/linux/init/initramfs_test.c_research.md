# Research: sources/linux/init/initramfs_test.c

## Purpose
`initramfs_test.c` is the KUnit suite for the initramfs extractor. It builds synthetic `newc` and `crc` cpio streams in memory, calls `unpack_to_rootfs()`, and validates the resulting rootfs objects and error paths.

## Important APIs/Data Structures
`struct initramfs_test_cpio` mirrors the cpio header fields plus filename and payload pointers. `fill_cpio()` serializes one or more records with correct 4-byte name and body padding. Test cases use `KUNIT_EXPECT_*`, `KUNIT_FAIL`, `init_stat()`, `init_unlink()`, `init_rmdir()`, `filp_open()`, and `kernel_read()`.

## Control Flow
Each test allocates a cpio buffer, fills it with one or more records, calls `unpack_to_rootfs()`, asserts success or failure, then removes any files/directories it created. The suite covers normal file and directory extraction, unterminated filename rejection, data readback, crc checksum pass/fail, hardlink creation without a trailer, many small entries, intentionally padded filenames, and skipping an oversize path while still accepting a following valid entry.

## Dependencies
The suite depends on KUnit, init syscall wrappers, VFS file operations, timekeeping for mtime comparison, and `initramfs_internal.h` for `unpack_to_rootfs()` and `CPIO_HDRLEN`.

## Integration Points
The suite is registered with `kunit_test_init_section_suites(&initramfs_test_suite)`, so it runs in the init section before init memory is freed. It validates behavior used by `populate_rootfs()` in `initramfs.c`.

## Risks
Tests operate on the live early rootfs namespace, so cleanup is important to avoid cross-test contamination. Negative tests intentionally create malformed archives and rely on the extractor returning an error before dangerous VFS calls. The checksum failure test documents that the already-written bad file remains until the test removes it.

## Test/Build Signals
The test suite name is `initramfs`. It is compiled as a GPL KUnit test module/source and runs through KUnit during init when enabled by the kernel test configuration.
