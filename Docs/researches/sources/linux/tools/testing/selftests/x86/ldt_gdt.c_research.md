# Research: sources/linux/tools/testing/selftests/x86/ldt_gdt.c

## Purpose
This selftest exercises x86 LDT and GDT descriptor behavior, including valid/invalid segment installation, access-right checks, multi-CPU context switching, exec inheritance, and GDT invalidation.

## Important APIs/Data Structures
It defines descriptor access-right constants, uses `struct user_desc`, `modify_ldt`, `set_thread_area`, `arch_prctl`, futex synchronization, signal recovery, a low counter page, and helper routines such as `check_valid_segment()`, `install_valid()`, `do_simple_tests()`, `do_multicpu_tests()`, `do_exec_test()`, and `test_gdt_invalidation()`.

## Control Flow
`main()` handles a special exec-test mode, sets up shared counter and low user descriptor state, runs simple descriptor tests, multi-CPU/thread tests, an exec preservation test, and GDT invalidation tests. Each stage increments `nerrs` on mismatches.

## Dependencies
It depends on x86 segmentation APIs, 32-bit support for some paths, pthreads, futexes, signal handling, low-address mappings, and architecture-specific system calls.

## Integration Points
The x86 Makefile includes `ldt_gdt` in `TARGETS_C_32BIT_NEEDED`, adding it to 64-bit builds only when 32-bit support is available.

## Risks
The test touches old and subtle segmentation behavior; kernel config, architecture bitness, and low mapping restrictions can change execution paths. Signal-restorer handling is special on i386.

## Test/Build Signals
Runtime prints detailed descriptor checks and exits with `nerrs ? 1 : 0`. Build coverage depends on multilib support because some behavior needs 32-bit compatibility.
