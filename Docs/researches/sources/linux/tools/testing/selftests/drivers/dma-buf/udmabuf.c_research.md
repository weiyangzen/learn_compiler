# Research: sources/linux/tools/testing/selftests/drivers/dma-buf/udmabuf.c

## Purpose
validates the userspace DMA-BUF provider ABI exposed by `/dev/udmabuf`, including rejected unaligned create requests, valid single-buffer creation, multi-entry list creation, and page migration behavior for regular and huge-page memfds.

## Important APIs/Data Structures
- Functions/classes: `create_memfd_with_seals`, `create_udmabuf_list`, `write_to_memfd`, `compare_chunks`, `main`.
- Constants/macros: `_GNU_SOURCE`, `__EXPORTED_HEADERS__`, `TEST_PREFIX`, `NUM_PAGES`, `NUM_ENTRIES`, `MEMFD_SIZE`.

## Control Flow
Initializes kselftest plan, opens `/dev/udmabuf`, creates sealed memfds, runs negative `UDMABUF_CREATE` alignment/type cases, creates valid buffers, maps and writes page markers, creates a multi-entry list, compares mapped chunks, then repeats migration-oriented cases for regular and huge-page memfds.

## Dependencies
- `<stdio.h>`
- `<stdlib.h>`
- `<unistd.h>`
- `<string.h>`
- `<errno.h>`
- `<fcntl.h>`
- `<malloc.h>`
- `<stdbool.h>`
- `<sys/ioctl.h>`
- `<sys/syscall.h>`
- `udmabuf`

## Integration Points
Integrates the userspace kselftest harness with the kernel udmabuf driver, memfd/hugetlb memory, and DMA-BUF mmap/ioctl ABI validation.

## Risks
The udmabuf tests require `/dev/udmabuf`, memfd sealing, ioctl ABI compatibility, and enough memory for migration cases; huge-page paths depend on hugetlb availability.

## Test/Build Signals
Build signal is successful kselftest compilation with the Linux headers used by this tree; runtime signal is kselftest TAP output, skip/fail exit codes, and helper-specific assertions. The file has explicit skip paths for unavailable features.
