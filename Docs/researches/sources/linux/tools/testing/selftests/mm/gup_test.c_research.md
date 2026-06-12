# Research: sources/linux/tools/testing/selftests/mm/gup_test.c

**Purpose:** This command-line test and benchmark frontend drives the kernel debugfs GUP test interface. It can benchmark fast GUP, pin-fast, long-term pinning, run basic tests, or dump selected user pages.

**Important APIs/data structures:** It uses `struct gup_test` from `<mm/gup_test.h>`, ioctl commands such as `GUP_FAST_BENCHMARK`, `PIN_FAST_BENCHMARK`, `PIN_LONGTERM_BENCHMARK`, `GUP_BASIC_TEST`, `PIN_BASIC_TEST`, and `DUMP_USER_PAGES_TEST`, plus `GUP_TEST_FLAG_DUMP_PAGES_USE_PIN`. Global state stores command, size, repeats, debugfs fd, and a print mutex.

**Control flow:** `main()` parses options for command type, mapping size, repeat count, pages per ioctl, thread count, THP advice, file path, shared/private mode, hugepage mode, write flags, and dump page indexes. It opens the selected file and `/sys/kernel/debug/gup_test`, maps memory, optionally applies THP policy, then starts one or more `gup_thread()` workers. Each worker copies the `gup_test` arguments, calls the selected ioctl, prints timing or completion information, and emits a kselftest result.

**Dependencies:** Requires debugfs `gup_test`, pthreads, mmap, kselftest, `vm_util.h`, and matching kernel UAPI definitions.

**Integration points:** It is a user-space driver for kernel GUP benchmark and validation ioctls.

**Risks:** Running without root or without mounted debugfs skips/fails early. Benchmark timing is workload and mapping-policy sensitive.

**Test/build signals:** Plan size equals requested thread count; each worker contributes one kselftest result.
