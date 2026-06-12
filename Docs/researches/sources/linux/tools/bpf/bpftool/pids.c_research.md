# Research: sources/linux/tools/bpf/bpftool/pids.c

## Purpose
`pids.c` builds and emits mappings from BPF object IDs to userspace processes that hold file references to those objects. It is used by bpftool object display code to annotate programs, maps, links, or BTF objects with owning PIDs and command names.

## Important APIs/Data Structures
The public functions are `build_obj_refs_table()`, `delete_obj_refs_table()`, `emit_obj_refs_plain()`, and `emit_obj_refs_json()`. It stores `obj_refs` values in a libbpf `hashmap`, keyed by BPF object ID, populated from `struct pid_iter_entry` records produced by the `pid_iter` BPF skeleton.

## Control Flow
When skeleton support is enabled, `build_obj_refs_table()` opens and loads the generated `pid_iter` skeleton, sets the target object type in rodata, attaches the iterator, creates an iterator fd, reads fixed-size `pid_iter_entry` records, and accumulates unique PID references per object ID. Emit helpers look up a specific ID and print PIDs in JSON or plain form. When bpftool is built without skeletons, the public API becomes a no-op or `-ENOTSUP`.

## Dependencies
The file depends on libbpf skeleton generation, `skeleton/pid_iter.h`, `pid_iter.skel.h`, libbpf hashmaps, BPF iterator support, and bpftool common helpers.

## Integration Points
Other bpftool commands call these helpers while showing object metadata. The BPF side is implemented in `skeleton/pid_iter.bpf.c`.

## Risks
Kernel BPF iterator support may be absent; the code treats load failure as non-fatal so bpftool still works without PID annotations. The read stream must remain aligned to `pid_iter_entry`. Memory allocation failures degrade annotations and log errors.

## Test/Build Signals
Build coverage depends on skeleton generation unless `BPFTOOL_WITHOUT_SKELETONS` is set. Runtime signals are object listings that include `pids` arrays or plain PID lists when processes hold BPF fds.
