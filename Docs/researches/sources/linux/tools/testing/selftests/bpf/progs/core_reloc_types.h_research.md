# Research: sources/linux/tools/testing/selftests/bpf/progs/core_reloc_types.h

## Purpose
Header defining CO-RE relocation fixture types shared by BPF selftests. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- No standalone maps or section programs are declared; the important surface is the header declarations/macros consumed by including tests.
Type declarations visible in this file include `struct core_reloc_kernel_output`, `struct core_reloc_module_output`, `struct core_reloc_flavors`, `struct core_reloc_flavors__err_wrong_name`, `struct core_reloc_nesting_substruct`, `struct core_reloc_nesting`, `struct core_reloc_nesting___anon_embed`, `struct core_reloc_nesting___struct_union_mixup`, `struct core_reloc_nesting___extra_nesting`, `struct core_reloc_nesting___dup_compat_types`, `struct core_reloc_nesting___dup_compat_types__2`, `struct core_reloc_nesting___dup_compat_types__3`, and 45 more.

## Control Flow
- No loadable `SEC(...)` program is defined; this file contributes declarations, constants, or inline helpers consumed by other selftests.

## Dependencies
- Source-level dependencies are `<stdint.h>`, `<stdbool.h>`.
- Local preprocessor symbols shape test cases: `__bpf_aligned`.

## Integration Points
- Included by neighboring BPF programs at compile time; it has no standalone attach point in this source.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<stdint.h>`, `<stdbool.h>`.
- Important local macros/constants: `__bpf_aligned`.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
