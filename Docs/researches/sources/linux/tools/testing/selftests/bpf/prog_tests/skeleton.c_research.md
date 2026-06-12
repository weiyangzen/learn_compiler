# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/skeleton.c

## Purpose
This test validates libbpf skeleton handling for global data sections, rodata, dynamic data/rodata sections, kconfig variables, map mmap flags, and embedded ELF byte access. It ensures values can be initialized before load and observed after attach-triggered BPF execution.

## Important APIs/data structures
The local packed `struct s` matches BPF-side global data layout. The generated `test_skeleton` skeleton exposes typed section pointers for `.bss`, `.data`, `.data.dyn`, `.rodata`, `.rodata.dyn`, `.kconfig`, and data maps such as `data_non_mmapable`. It also exposes `test_skeleton__elf_bytes()`.

## Control flow
`test_skeleton()` opens the skeleton, verifies kconfig is not mapped before load, checks initial global values, modifies data/bss/rodata fields before load, loads the object, verifies values survived load, mutates runtime inputs, attaches the program, and triggers a tracepoint with `usleep(1)`. It then validates output globals, kconfig-derived values, dynamic arrays, read-mostly data, a huge array sentinel, non-mmapable map behavior, and embedded ELF byte access.

## Dependencies
The test depends on libbpf skeleton generation, global data map mmap support, kconfig extern resolution, tracepoint attachment, `mmap()`, and kernel BPF syscall/kconfig availability.

## Integration points
It is a broad integration test between generated skeleton C APIs, libbpf object lifecycle, BPF global data maps, kernel config externs, and tracepoint-triggered BPF execution.

## Risks
Failures can come from skeleton generator changes, map flag changes, alignment/layout mismatches for packed structs, kconfig resolution differences, missing tracepoint execution, or changes in dynamic data section support.

## Test/build signals
Passing requires all initial, pre-load, post-load, and post-attach assertions to match; `mmap()` of `data_non_mmapable` must fail; map flags must be zero for that map; and `test_skeleton__elf_bytes()` must return a non-null pointer with a non-negative size.
