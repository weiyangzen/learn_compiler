# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/linked_vars.c

## Purpose
Checks variable linking across multiple BPF object files, including `.bss`, `.data`, `.rodata`, and weak variable resolution. It verifies that user-initialized BSS inputs and winner weak definitions are visible after link/load.

## Important APIs/data structures
Uses `linked_vars.skel.h` with `linked_vars__open()`, BSS input fields `input_bss1`, `input_bss2`, `input_bss_weak`, and output fields for BSS/data/rodata. The expected weak data winner contributes `10`; the expected weak rodata winner contributes `100`.

## Control flow
The test opens the skeleton, initializes BSS inputs before load, loads and attaches the program, triggers with `SYS_getpgid`, then asserts summed outputs for BSS, data, and rodata variables. The skeleton is destroyed in cleanup.

## Dependencies
Depends on the linked BPF object and libbpf skeleton generation. Uses `test_progs.h` assertions and a syscall trigger.

## Integration points
The host test verifies libbpf's linked variable model through the generated skeleton's direct data-map access. It is part of the BPF selftest linked-object coverage.

## Risks
Expected values encode BPF-side initializers and weak symbol selection. Any change to linked object order, symbol strength, or variable initialization requires updating these assertions.

## Test/build signals
A pass requires successful open/load/attach and exact output sums: BSS `6000`, data `13`, and rodata `133` on both checked output fields.
