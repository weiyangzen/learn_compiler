# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_mod_race.c

## Purpose

This file constructs a race between BPF verifier module reference acquisition and a module that is still initializing. It verifies that programs using ksyms or kfuncs from a well-formed but uninitialized module fail to load with `ENXIO` instead of taking a reference that can later become a use-after-free.

## Important APIs/data structures

- Skeletons: `bpf_mod_race`, `ksym_race`, and `kfunc_call_race`.
- `struct test_config` abstracts the failing skeleton's open/load and destroy functions.
- `enum bpf_test_state` and atomic `state` coordinate the loader thread with the main test.
- Userfaultfd APIs: `sys_userfaultfd()`, `UFFDIO_API`, `UFFDIO_REGISTER`, and `struct uffd_msg`.
- Module helpers: `load_bpf_testmod(false)` and `unload_bpf_testmod(false)`.

## Control flow

`serial_test_bpf_mod_race()` runs two subtests: one for ksym module BTF references and one for kfunc BTF references. `test_bpf_mod_race_config()` maps a faulting page, unloads the test module, opens the race skeleton, configures BPF rodata with the current tgid, an injected error, and the fault address, then attaches the BPF program. It registers the page with userfaultfd and starts a thread that attempts to load `bpf_testmod`.

The fmod_ret BPF program blocks the module loader on a copy from the registered fault address. Once userfaultfd reports the page fault, the test tries to load the configured ksym or kfunc skeleton. Correct behavior is failure with `errno == ENXIO` and BPF-side `res_try_get_module == false`. Closing userfaultfd unblocks module loading, which then fails by injected error, and the test restores the module.

## Dependencies

The file depends on pthreads, atomics, mmap, userfaultfd, Linux module state, `testing_helpers.h`, and the generated skeletons. It requires permissions and kernel support for userfaultfd and loading/unloading `bpf_testmod`.

## Integration points

The exported entrypoint is `serial_test_bpf_mod_race()`. It integrates with the module-loading helper infrastructure and uses a BPF fmod_ret program to pause kernel module initialization at a precise point before verifying another BPF program load.

## Risks

The test is highly timing-sensitive and intentionally manipulates module state. A failure to block on userfaultfd, close the fd, join the loader thread, or restore `bpf_testmod` can affect later tests. If userfaultfd is disabled by system policy, setup fails. The code uses an atomic state machine but still relies on busy waiting around BPF-side `bpf_blocking`.

## Test/build signals

Build success requires the three skeleton headers and module helper declarations. Runtime success requires the loader thread to block, a userfaultfd page-fault event to arrive, ksym and kfunc skeleton loads to fail with `ENXIO`, the BPF race skeleton to report failed module acquisition, and `bpf_testmod` to be restored at cleanup.
