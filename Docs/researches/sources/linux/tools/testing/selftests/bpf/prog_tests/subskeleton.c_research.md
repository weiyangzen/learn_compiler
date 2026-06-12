# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/subskeleton.c

## Purpose
This file tests libbpf subskeleton access both from a generated top-level skeleton and from a generic in-memory `bpf_object`. It verifies that subskeleton variables, programs, maps, weak externs, and kconfig fields resolve correctly.

## Important APIs/data structures
The file uses `test_subskeleton` and `test_subskeleton_lib.subskel` generated APIs. Helpers `subskeleton_lib_setup()` and `subskeleton_lib_subresult()` access rodata, data, BSS, programs, maps, weak variables, extern variables, and kconfig through the subskeleton. Generic-object flow uses `test_subskeleton__elf_bytes`, `bpf_object__open_mem`, `bpf_map__initial_value`, and `bpf_program__attach`.

## Control flow
`subtest_skel_subskeleton()` opens the full skeleton, initializes top-level and library data, loads/attaches, triggers execution, and checks `out1`. `subtest_obj_subskeleton()` opens the same ELF bytes through generic libbpf APIs, writes initial rodata through map initial values and the subskeleton setup helper, loads, attaches `handler1`, triggers, then reads `.bss` and validates the same calculated output. `test_subskeleton()` runs both.

## Dependencies
Dependencies include generated skeleton and subskeleton headers, libbpf object-in-memory APIs, tracepoint/probe trigger during `usleep`, and kconfig availability in the BPF object.

## Integration points
This is a libbpf API compatibility test showing that subskeletons can be layered on both generated skeleton-owned objects and generic `bpf_object` instances.

## Risks
Data layout and symbol names across top-level and subskeleton headers must stay synchronized. Generic-object setup is more manual and can fail if `.rodata`/`.bss` map names or program names change.

## Test/build signals
Passing signals are successful subskeleton opens, expected library result `1+2+3+4+5+6`, valid program and map names, correct weak/extern/kconfig values, and top-level output equal to library result times 10.
