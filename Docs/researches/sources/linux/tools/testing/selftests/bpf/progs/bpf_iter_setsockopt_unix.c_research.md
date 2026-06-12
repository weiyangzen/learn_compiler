# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_iter_setsockopt_unix.c

## Purpose
Implements BPF iterator selftest logic for sections `iter/unix, license`. It walks kernel or BPF objects exposed through iterator contexts and records counters or sequence output consumed by the selftest harness.

## Important APIs/Data Structures
Sections: `iter/unix`, `license`. Maps/data: no BPF map definition in this file. Functions/callbacks: `cmpname`, `change_sndbuf`; BPF_PROG-style wrappers: 0. Globals and knobs: `sun_path`, `sndbuf_setsockopt`, `sndbuf_getsockopt`, `sndbuf_getsockopt_expected`, `_license`. Kernel/user visible structs or local type references: `unix_sock`, `bpf_iter__unix`. Helper/kfunc calls observed: `bpf_getsockopt`, `bpf_setsockopt`.

## Control Flow
The iterator callback receives a typed iterator context, exits early when the current element is null, then reads the exposed object and updates global counters or writes a seq-file record. Sleepable variants use `iter.s/...` sections to validate the sleepable attach mode.

## Dependencies
Includes: `vmlinux.h`, `bpf_tracing_net.h`, `bpf/bpf_helpers.h`, `limits.h`. Defined macros: `AUTOBIND_LEN`, `NR_CASES`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability; test-local network constant/type aliases.

## Integration Points
Loaded by iterator selftests through libbpf skeletons, then attached to a pin, link, or iterator fd. Results are observed from seq output, global variables, or map contents.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive; context field accesses depend on BTF names and attach-type specific verifier constraints

## Test/Build Signals
successful clang/libbpf build must preserve section names `iter/unix`, `license`; iterator run should produce expected seq output or global counter changes without verifier rejection.
