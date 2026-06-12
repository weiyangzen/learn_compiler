# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_sockmap.c

## Purpose
Implements BPF iterator selftest logic for sections `license, .maps, .maps, .maps, iter/sockmap`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `license`, `.maps`, `iter/sockmap`. Maps/data: `sockmap` (BPF_MAP_TYPE_SOCKMAP, key __u32, value __u64); `sockhash` (BPF_MAP_TYPE_SOCKHASH, key __u32, value __u64); `dst` (BPF_MAP_TYPE_SOCKHASH, key __u32, value __u64). Functions/callbacks: `copy`; BPF_PROG-style wrappers: 0. Globals and knobs: `_license`, `elems`, `socks`. Kernel/user visible structs or local type references: `bpf_iter__sockmap`, `sock`. Helper/kfunc calls observed: `bpf_map_delete_elem`, `bpf_map_update_elem`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `errno.h`. Defined macros: none declared in this file. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; map value/key shape changes can break skeleton layout or harness expectations; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `license`, `.maps`, `iter/sockmap`; iterator run should produce expected seq output or global counter changes without verifier rejection.
