# Folder Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix

Derived from accepted per-file research for learn_compiler subset B.

- direct_file_count: 64
- recursive_file_count: 73
- direct_child_folder_count: 1

## Direct Files
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-sigbus.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-symbolize-bad-path.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asan-symbolize-sanity-test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/asprintf.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/assign_large_valloc_to_global.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/bcmp_test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/closed-fds.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/concurrent_overflow.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-fork.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-module-unloaded.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-reset.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/current_allocated_bytes.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/deep_call_stack.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/deep_thread_stack.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/dlclose-test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fake_stack_gc.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fakestack_alignment.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fgets_fputs.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/fread_fwrite.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/free_hook_realloc.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/freopen.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/gc-test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/glob.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/global-registration.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error-signals.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error-torture.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/halt_on_error_suppress_equal_pcs.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/handle_abort_on_error.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/high-address-dereference.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/ignore_free_hook.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/init-order-pthread-create.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/interception-in-shared-lib-test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/invalid-pointer-pairs-threads.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/ioctl.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/large_allocator_unpoisons_on_free.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/lit.local.cfg.py
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/lto-constmerge-odr.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/mapped_mem_interceptors.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/mmap_limit_mb.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/multiple_sigaltstack.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_uaf_test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/new_array_cookie_with_new_from_class.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/no-fd.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/no_asan_gen_globals.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/print_cmdline.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/readv.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/setproctitle.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/shared-lib-test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/stack-overflow.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/stack-use-after-return.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/start-deactivated.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strchr.c
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strerror_r_test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strndup_oob_test.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/strndup_oob_test2.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/tsd_dtor_leak.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/unpoison-alternate-stack.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/wait.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/wait3.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/wait4.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/waitid.cpp
- sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/wcrtomb.c

## Child Folders
- asan_symbolize_script
