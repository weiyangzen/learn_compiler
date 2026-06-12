# Research: sources/linux/kernel/bpf/bpf_struct_ops.c

## Purpose

This file implements BPF `struct_ops`, which lets BPF programs provide implementations for function-pointer members of selected kernel operation structs. It validates BTF descriptions, creates a special single-entry map holding user and kernel versions of the ops struct, builds trampolines from kernel function pointers to BPF programs, manages registration with the owning subsystem, and supports optional `BPF_F_LINK` lifecycle control.

## Important APIs/Data Structures

- `struct bpf_struct_ops_value` wraps `struct bpf_struct_ops_common_value` plus cacheline-aligned operation data.
- `struct bpf_struct_ops_map` embeds `struct bpf_map` and stores the selected `bpf_struct_ops_desc`, update lock, BPF links, trampoline ksyms, trampoline image pages, BTF object, userspace value, and kernel value.
- `struct bpf_struct_ops_link` is the BPF link wrapper used when a `BPF_F_LINK` map is registered through link create/update/detach.
- `bpf_struct_ops_desc_init()` validates the BTF struct and matching `bpf_struct_ops_<name>` value wrapper, prepares function models, and records nullable/refcounted argument metadata from CFI stub prototypes.
- `bpf_struct_ops_map_update_elem()` is the main conversion path from a userspace map value containing program FDs into a kernel ops struct containing trampoline pointers.
- `bpf_struct_ops_link_create()`, `bpf_struct_ops_map_link_update()`, and `bpf_struct_ops_map_link_detach()` implement link-managed registration, replacement, and teardown.
- Exported helpers `bpf_struct_ops_get()`, `bpf_struct_ops_put()`, `bpf_struct_ops_id()`, and `bpf_prog_get_assoc_struct_ops()` expose map-backed ops state to subsystems and BPF program context.

## Control Flow

- Descriptor initialization builds the static contract for one struct_ops type. It finds the target struct and value wrapper in BTF, rejects unsupported members, distills function pointer prototypes into trampoline models, and uses stub function parameter suffixes such as `__nullable` and `__ref` to populate verifier argument metadata.
- Map allocation validates a single `u32` key, one max entry, allowed flags, and a BTF value type ID. It gets vmlinux or module BTF, finds the matching descriptor, checks value size, allocates `struct bpf_struct_ops_map`, userspace value storage, link arrays, and ksym arrays.
- Map update accepts only key `0` and zero flags. It validates padding holes, rejects non-initial state, copies the userspace value, and walks every member of the ops struct.
- During member conversion, module owner members are filled with `BPF_MODULE_OWNER`, subsystem-specific `init_member` callbacks may handle custom members, non-function-pointer members must remain zero, and function-pointer members are interpreted as BPF program FDs.
- For each program FD, the update path gets the program, verifies type, attach BTF ID, and attach member index, creates a BPF link, associates the program with the map, allocates a ksym, prepares or reuses trampoline image pages, writes the trampoline pointer into kernel data, and replaces the userspace field with the program ID.
- After optional subsystem validation and trampoline page protection, non-link maps call the subsystem `reg` callback and transition to `INUSE`; link maps transition to `READY` and wait for `bpf_struct_ops_link_create()` to call `reg`.
- Deletion of non-link maps atomically transitions `INUSE` to `TOBEFREE`, calls subsystem `unreg`, and drops the map reference. Link detach/update paths use `update_mutex` to serialize subsystem unregister/register and RCU replacement of the linked map.
- Freeing dissociates programs, removes ksyms, waits for RCU and RCU tasks grace periods so in-flight trampoline execution finishes, then frees trampoline images and map-side allocations.

## Dependencies

- The implementation depends on BTF type lookup, verifier function-model distillation, BPF trampoline architecture hooks, JIT module memory accounting, BPF map and link infrastructure, kallsyms, RCU, refcounting, mutexes, wait queues, and ksym registration.
- Subsystem-specific behavior is supplied through `struct bpf_struct_ops` callbacks such as `init`, `init_member`, `validate`, `reg`, `unreg`, and optional `update`.
- CFI stub arrays in `st_ops->cfi_stubs` are required both for trampoline targets and for argument metadata extraction.
- Module BTF support is used when maps are created with `BPF_F_VTYPE_BTF_OBJ_FD`.

## Integration Points

- Userspace interacts through `BPF_MAP_TYPE_STRUCT_OPS` map create, update, lookup, delete, and optional BPF link create/update/detach operations.
- BPF struct_ops programs integrate by using `BPF_PROG_TYPE_STRUCT_OPS`, attaching to the struct type BTF ID, and setting `expected_attach_type` to the member index.
- Kernel subsystems integrate by registering a `bpf_struct_ops` descriptor and implementing callbacks that know how to register and unregister the concrete kernel ops struct.
- Trampoline images bridge kernel function-pointer calls to BPF programs while preserving ksym visibility for diagnostics.
- Program association APIs let kfuncs or other BPF runtime code discover the struct_ops object associated with a running program.

## Risks

- The map update path has many staged resources: program refs, links, ksyms, image pages, user/kernel values, and subsystem registration. Error unwinding must keep all of them consistent.
- State transitions use release/acquire ordering and `cmpxchg`. Incorrect state handling can expose partially initialized ops structs or unregister an object twice.
- Trampoline memory has strict size, page count, protection, and grace-period requirements. Freeing too early can race with in-flight indirect calls.
- BTF metadata is part of the safety contract. Incorrect value wrapper layout, stub names, nullable/refcount suffixes, or function models can lead to verifier mistakes or rejected maps.
- Link update only permits replacement with the same struct_ops descriptor and requires subsystem `update` support. Callers that assume arbitrary map replacement will fail.
- Module-backed BTF maps depend on holding module ownership correctly for the map lifetime.

## Test/Build Signals

- Build signal: architecture trampoline hooks, BTF IDs for `struct module` and `bpf_struct_ops_common_value`, and optional network test-run support must compile for the target configuration.
- Descriptor signal: boot or registration logs should not emit warnings about missing structs, bad value wrappers, unsupported members, missing CFI stubs, or invalid function prototypes.
- Map signal: map create should reject wrong key size, max entries, flags, missing value type ID, wrong value size, and unsupported BTF object usage.
- Update signal: tests should cover zero-hole validation, invalid program FD rejection, wrong program type or attach index rejection, successful trampoline creation, and cleanup after mid-update failure.
- Lifecycle signal: non-link maps should transition `INIT -> INUSE -> TOBEFREE`, while link maps should transition `INIT -> READY` and then register/unregister through link create, update, detach, poll, and dealloc.
