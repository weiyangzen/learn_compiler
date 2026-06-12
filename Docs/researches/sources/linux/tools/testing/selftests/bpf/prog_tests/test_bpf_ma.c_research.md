# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_bpf_ma.c

## Purpose
This file tests BPF memory allocator scenarios by selecting individual programs from the `test_bpf_ma` skeleton, filling rodata with BTF type ids for data-size-specific structs, attaching the selected program, and checking the program-reported error value.

## Important APIs/data structures
The test uses `struct test_bpf_ma`, libbpf BTF APIs `bpf_object__btf()` and `btf__find_by_name_kind()`, and generated rodata arrays `data_sizes`, `data_btf_ids`, `percpu_data_sizes`, and `percpu_data_btf_ids`. It selects programs with `bpf_object__find_program_by_name()` and enables autoload only for the requested subtest.

## Control flow
`test_test_bpf_ma()` starts four subtests: batch alloc/free, free through map free, percpu batch alloc/free, and percpu free through map free. Each calls `do_bpf_ma_test()` with the BPF program name. That helper opens the skeleton, obtains BTF, resolves BTF struct ids named `bin_data_<size>` and `percpu_bin_data_<size>`, writes those ids into rodata, enables the named program, loads and attaches the skeleton, sets `skel->bss->pid` to the current process, sleeps briefly, and asserts `skel->bss->err == 0`.

## Dependencies
The file depends on BTF metadata in the BPF object, generated `test_bpf_ma.skel.h`, libbpf skeleton support, and the BPF memory allocator features exercised by the selected programs. Headers include pthread/sched/stdbool, though the user-space driver itself mainly uses BTF and assertions.

## Integration points
It bridges user-space BTF discovery with BPF rodata configuration so the BPF programs can allocate/free typed data. The attachment path and current PID gate allow the BPF side to run in response to the test process.

## Risks
The BTF struct name convention is part of the contract; renaming BPF-side structs or changing rodata array sizes breaks setup. The `usleep(1)` assumes the attached program has enough time/opportunity to run after setting `pid`. Only `err` is checked, so detailed allocator behavior is delegated to the BPF program.

## Test/build signals
Passing requires skeleton open, BTF availability, successful BTF id lookup for every configured size, program lookup, skeleton load/attach, and zero BSS error. Build requires BTF-enabled BPF object generation.
