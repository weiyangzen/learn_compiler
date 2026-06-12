# Research: sources/linux/tools/lib/bpf/relo_core.h

## Purpose
Declares libbpf's internal CO-RE relocation data structures and function contracts shared by relocation calculation and callers that patch BPF instructions.

## Important APIs/Data Structures
`struct bpf_core_cand` pairs a BTF object with a type ID. `struct bpf_core_cand_list` stores candidate target types. `BPF_CORE_SPEC_MAX_LEN` bounds access paths at 64 elements. `struct bpf_core_accessor` describes one resolved field or array step. `struct bpf_core_spec` stores raw access indices, high-level semantic accessors, root type, relocation kind, and computed bit offset. `struct bpf_core_relo_res` stores original and target values, poisoning/validation flags, and field-size metadata for load/store resizing.

## Control Flow
The header does not implement control flow; it defines the shape of data passed from parsing to matching, relocation calculation, and instruction patching. Callers allocate scratch `bpf_core_spec` objects and pass candidate lists to `bpf_core_calc_relo_insn`.

## Dependencies
Includes `linux/bpf.h` for relocation kinds and BPF instruction definitions. It relies on external BTF types declared elsewhere.

## Integration Points
Included by `relo_core.c` and by libbpf loader code that invokes CO-RE relocation. It forms the contract between BTF candidate discovery and low-level instruction mutation.

## Risks
The fixed maximum spec length can reject deeply nested accessors. `bpf_core_relo_res` fields must remain consistent with patching rules; misinterpreting `validate`, `poison`, or `fail_memsz_adjust` can cause unsafe or noisy relocation behavior.

## Test/Build Signals
Compilation validates struct visibility and BPF type availability. Behavioral tests are in users of this header: parse, candidate match, relocation result, and patch tests should exercise all fields of `bpf_core_relo_res`.
