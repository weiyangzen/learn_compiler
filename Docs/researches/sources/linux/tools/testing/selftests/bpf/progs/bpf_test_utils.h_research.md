# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_test_utils.h

## Purpose
Provides shared definitions used by nearby BPF selftest programs. It centralizes macros, constants, inline helpers, or local type shims so individual BPF objects can compile against stable test-facing names.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: `clobber_regs_stack`; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: `bpf_strtoul`.

## Control Flow
Execution enters through the declared BPF sections and flows through `clobber_regs_stack`. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: `bpf/bpf_helpers.h`, `bpf_misc.h`. Defined macros: `__BPF_TEST_UTILS_H__`. Test-loader annotations: none declared in this file. Build depends on test_loader BTF decl-tag annotations.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
helper/kfunc availability and allowed-program-type rules are kernel-version sensitive

## Test/Build Signals
BPF object compilation plus the matching selftest subcase is the practical signal.
