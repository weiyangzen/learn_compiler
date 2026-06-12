# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/gzip_vas.c

## Purpose
Provides the shared VAS/NX-GZIP user-mode transport layer used by compression and decompression test binaries.

## Important APIs/Data Structures
Defines `struct nx_handle`, global `nx_fault_storage_address`, public functions `nx_function_begin()`, `nx_function_end()`, `nxu_submit_job()`, `nxu_sigsegv_handler()`, and `nxu_touch_pages()`, plus internal `open_device_nodes()`, `nx_wait_for_csb()`, and `nxu_run_job()`.

## Control Flow
A test opens `/dev/crypto/nx-gzip`, issues `VAS_TX_WIN_OPEN`, mmaps the send window, copies/pastes a CRB to the accelerator, polls the CSB for completion, handles translation faults by touching pages and retrying, then unmaps/closes the handle.

## Dependencies
Uses VAS ioctl definitions, NX request structures, copy/paste inline assembly, debug macros, PowerPC timebase/priority instructions, mmap/ioctl/signal APIs, and endian-aware NX accessors.

## Integration Points
Linked into both `gzfht_test` and `gunz_test` by the nx-gzip Makefile. It is the boundary between test stream logic and the kernel VAS device.

## Risks
Resource lifetime is delicate: `open_device_nodes()` closes the fd after mmap while storing it in the handle, so fd semantics must match kernel expectations. Poll timeouts, paste retry behavior, and page-fault recovery can hide or expose hardware/kernel bugs.

## Test/Build Signals
Successful jobs return valid CSB status with `csb_v` set and no completion error. Build signal is both NX test binaries linking against this shared transport.
