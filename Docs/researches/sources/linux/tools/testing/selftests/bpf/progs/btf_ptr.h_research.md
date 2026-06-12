# Research: sources/linux/tools/testing/selftests/bpf/progs/btf_ptr.h

## Purpose
Provides shared definitions used by nearby BPF selftest programs. It centralizes macros, constants, inline helpers, or local type shims so individual BPF objects can compile against stable test-facing names.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: `btf_ptr`. Helper/kfunc calls observed: none declared in this file.

## Control Flow
Execution enters through the declared BPF sections and flows through none declared in this file. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `vmlinux.h`. Defined macros: `btf_ptr`, `BTF_F_COMPACT`, `BTF_F_NONAME`, `BTF_F_PTR_RAW`, `BTF_F_ZERO`. Test-loader annotations: none declared in this file. Build depends on kernel BTF/vmlinux type availability.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
main risk is silent behavioral drift if globals, section names, or expected return values stop matching the user-space harness

## Test/Build Signals
BPF object compilation plus the matching selftest subcase is the practical signal.
