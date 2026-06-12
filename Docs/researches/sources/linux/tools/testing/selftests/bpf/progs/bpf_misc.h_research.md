# Research: sources/linux/tools/testing/selftests/bpf/progs/bpf_misc.h

## Purpose
Provides shared definitions used by nearby BPF selftest programs. It centralizes macros, constants, inline helpers, or local type shims so individual BPF objects can compile against stable test-facing names.

## Important APIs/Data Structures
Sections: none declared in this file. Maps/data: no BPF map definition in this file. Functions/callbacks: none declared in this file; BPF_PROG-style wrappers: 0. Globals and knobs: none declared in this file. Kernel/user visible structs or local type references: none declared in this file. Helper/kfunc calls observed: none declared in this file.

## Control Flow
Execution enters through the declared BPF sections and flows through none declared in this file. The code mostly uses straight-line test logic with helper calls and global counters to make the selftest result observable.

## Dependencies
Includes: none declared in this file. Defined macros: `__BPF_MISC_H__`, `XSTR`, `STR`, `QUOTE`, `EXPAND_QUOTE`, `__test_tag`, `__msg`, `__not_msg`, `__xlated`, `__jited`, `__failure`, `__success`; plus 55 more. Test-loader annotations: `__success`, `__failure`, `__msg`, `__arch_x86_64`, `__retval`, `__description`, `__log_level`, `__flag`, `__auxiliary`, `__btf_path`; plus 3 more. Build depends on standard libbpf helper headers and kernel UAPI types.

## Integration Points
Included directly by listed BPF selftest sources; it has no standalone attach point but affects compilation, verifier expectations, and generated BTF for consumers.

## Risks
negative fixture must fail for the intended verifier/relocation reason, not for unrelated compile drift

## Test/Build Signals
generic test_loader reads decl-tag annotations `__success`, `__failure`, `__msg`, `__arch_x86_64`, `__retval`, `__description`, `__log_level`, `__flag`, `__auxiliary`, `__btf_path`, `__arch_arm64`, `__arch_riscv64`; plus 1 more; BPF object compilation plus the matching selftest subcase is the practical signal.
