# Research: sources/linux/kernel/bpf/prog_iter.c

## Purpose
This file registers the `bpf_prog` BPF iterator target. It lets BPF iterator programs walk all BPF programs by ID and emit custom sequence-file output.

## Important APIs/Data Structures
The iterator-private state is `struct bpf_iter_seq_prog_info` with a `prog_id` cursor. The iterator context is `struct bpf_iter__bpf_prog`, containing metadata and the current `struct bpf_prog *`. Registration uses `bpf_prog_reg_info`, `bpf_prog_seq_info`, and `bpf_prog_seq_ops`.

## Control Flow
The seq start callback obtains the current or next program with `bpf_prog_get_curr_or_next()` and advances the sequence position from zero. The next callback increments the cursor, releases the previous program with `bpf_prog_put()`, and obtains the next program. Show builds iterator metadata and runs the attached iterator program. Stop either runs the terminal in-stop callback when no object remains or releases the current program.

## Dependencies
The file depends on BPF iterator infrastructure, BPF program ID lookup/reference helpers, `seq_file`, BTF ID registration, and late initcall ordering.

## Integration Points
`bpf_prog_iter_init()` fills the context argument BTF ID and registers the target with `bpf_iter_reg_target()`. The preload iterator BPF program consumes this target to produce `progs.debug`.

## Risks
Reference balance is critical across start, next, and stop callbacks. The terminal in-stop callback must be invoked with NULL object state so iterator programs can finish cleanly. BTF ID assignment must happen before registration.

## Test/Build Signals
Build signals are BTF ID generation for `struct bpf_prog` and iterator core symbols. Runtime tests should cover program iteration, program refcount release, iterator stop callbacks, and preload `progs.debug` output.
