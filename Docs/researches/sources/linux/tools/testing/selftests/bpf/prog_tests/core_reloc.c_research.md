# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/core_reloc.c

## Purpose
Large table-driven CO-RE relocation harness covering kernel/module BTF, flavors, nesting, arrays, primitives, modifiers, pointers-as-arrays, integers, bitfields, field existence, type IDs, type-based checks, enum values, enum64 values, and btfgen-minimized BTF.

## Important APIs/data structures
Central structure is `struct core_reloc_test_case`, with object path, BTF source, input/output blobs, expected failure flags, attach target, setup, and trigger callbacks. Uses libbpf object APIs, `bpf_program__attach_raw_tracepoint`, `.bss` mmap, BTF parsing, and optional `bpftool gen min_core_btf`.

## Control flow
`run_core_reloc_tests` iterates cases, optionally generates minimal BTF, runs setup callbacks, opens BPF object with custom BTF, loads it, mmaps `.bss`, copies input, attaches a raw tracepoint or module trigger, and memcmp-checks output unless the case is expected to fail.

## Dependencies
Requires many BPF objects, target BTF files, vmlinux/module BTF, optional `bpf_testmod`, and `bpftool` for btfgen mode.

## Integration points
Directly exercises libbpf CO-RE relocation against synthetic and real kernel/module BTF.

## Risks
Huge case table makes failures precise but setup-heavy; missing test module or BTF files causes skips or failures.

## Test/build signals
Success is exact output blob match or expected load failure for every enabled case; btfgen mode skips unsupported cases.
