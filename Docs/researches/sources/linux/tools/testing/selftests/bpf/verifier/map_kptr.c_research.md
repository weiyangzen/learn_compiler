# Research: sources/linux/tools/testing/selftests/bpf/verifier/map_kptr.c

## Purpose
This file validates verifier rules for kernel pointers stored in map values (`kptr`). It tests immediate stores, access size/alignment, constant offset requirements, trusted/untrusted pointer typing, referenced versus unreferenced kptr behavior, `bpf_kptr_xchg`, and helper access restrictions.

## Important APIs/Data Structures
The cases use `BPF_LD_MAP_FD`, `BPF_FUNC_map_lookup_elem`, `BPF_FUNC_kptr_xchg`, `BPF_FUNC_this_cpu_ptr`, `BPF_FUNC_map_delete_elem`, `.fixup_map_kptr`, `.fixup_kfunc_btf_id`, BTF-derived pointer type names in diagnostics, and `BPF_PROG_TYPE_SCHED_CLS`.

## Control Flow
Most tests look up a map value, optionally inspect or derive offsets, then load, store, or exchange a kptr field. Negative tests cover nonzero immediate stores, non-DW access size, variable offsets, misalignment, untrusted pointer dereference, mismatched BTF struct IDs, invalid struct walks, and indirect helper access. Reference tests verify that xchg on referenced kptrs creates reference state that must be released or exchanged correctly.

## Dependencies
The file depends on map definitions with kptr fields, BTF type information, kfunc BTF ID fixups, helper prototypes, and verifier reference tracking.

## Integration Points
This is the primary integration surface between map value memory checking, BTF pointer typing, kptr lifetime rules, and helper/kfunc access policy.

## Risks
Kptr diagnostics encode detailed type-state names such as `untrusted_ptr_`, `rcu_ptr_or_null_`, and specific BTF struct names. Those can change when verifier type formatting or kernel test BTF definitions change. Reference-state tests are also sensitive to allocation instruction numbering.

## Test/Build Signals
Expected signals include rejections for `BPF_ST imm must be 0`, `kptr access size must be BPF_DW`, constant-offset violations, misaligned access, untrusted pointer access, mismatched kptr types, unreleased reference IDs, `store to referenced kptr disallowed`, and `kptr cannot be accessed indirectly by helper`; one unreferenced no-reference-state case accepts.
