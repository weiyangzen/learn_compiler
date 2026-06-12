# Research: sources/linux/tools/testing/selftests/bpf/testing_helpers.c

## Purpose
`testing_helpers.c` implements reusable user-space helpers for BPF selftests: numeric/test filter parsing, libbpf program loading with test flags, link/program introspection, module load/unload helpers, kernel RCU synchronization, translated-program retrieval, perf sysctl reading, and JIT detection.

## Important APIs/data structures
Public functions include `parse_num_list()`, `parse_test_list()`, `parse_test_list_file()`, `link_info_prog_id()`, `testing_prog_flags()`, `bpf_prog_test_load()`, `bpf_test_load_program()`, `read_perf_max_sample_freq()`, `load_module_params()`, `load_module()`, `try_unload_module()`, `unload_module()`, `load_bpf_testmod()`, `unload_bpf_testmod()`, `kern_sync_rcu()`, `get_xlated_program()`, and `is_jit_enabled()`. The global `extra_prog_load_log_flags` influences libbpf object load logging.

## Control flow
Filter parsing converts comma/range strings or files into `test_filter_set` and numeric bitsets. Program load helpers probe supported verifier test flags, OR them into load options, and load either object files or raw instructions. Module helpers wrap `finit_module` and `delete_module`, retrying unload after a kernel-side membarrier RCU sync. `get_xlated_program()` performs a two-step `bpf_prog_get_info_by_fd()` call: first to learn translated size, then to fetch instructions into allocated memory.

## Dependencies
The file depends on libbpf, Linux BPF syscalls, `test_progs.h`, `testing_helpers.h`, `disasm.h`, `linux/membarrier.h`, and POSIX file/syscall APIs.

## Integration points
It is shared by `test_progs`, `test_verifier`, `test_tag`, TCP tests, and many other BPF selftests. `load_bpf_testmod()` and `unload_bpf_testmod()` centralize lifecycle for `bpf_testmod.ko`. `testing_prog_flags()` allows verifier-stress flags to be adopted automatically when supported by the kernel.

## Risks
`parse_num_list()` uses `realloc(set, new_len)` with boolean element semantics; it relies on `sizeof(bool) == 1`. Module helpers need privileges and can fail due to busy modules or missing files. `get_xlated_program()` allocates based on kernel-reported size and returns caller-owned memory. JIT detection silently returns false if the sysctl is absent.

## Test/build signals
Build success validates the shared helper ABI. Runtime signals include parse errors, module load/unload printouts, skipped feature behavior from unsupported test flags, and translated-program fetch failures reported by callers.
