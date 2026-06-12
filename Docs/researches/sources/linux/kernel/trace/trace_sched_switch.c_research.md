# Research: sources/linux/kernel/trace/trace_sched_switch.c

## Purpose
`trace_sched_switch.c` records scheduler-related task metadata used by tracing output: saved command names and pid-to-tgid mappings. It registers scheduler tracepoint probes on demand and exposes saved metadata through tracefs files.

## Important APIs/Data Structures
- Reference counters `sched_cmdline_ref` and `sched_tgid_ref` decide whether scheduler tracepoint probes should be registered.
- `struct saved_cmdlines_buffer` stores pid-to-command-slot mappings, command-slot-to-pid mappings, ring index state, and command strings.
- `tgid_map` and `tgid_map_max` map pids to last observed tgids.
- Public helpers include `tracing_start_cmdline_record()`, `tracing_stop_cmdline_record()`, `tracing_start_tgid_record()`, `tracing_stop_tgid_record()`, `trace_save_cmdline()`, `trace_find_cmdline()`, `trace_find_tgid()`, `tracing_record_taskinfo()`, and `trace_alloc_tgid_map()`.
- File operations expose `saved_cmdlines`, `saved_cmdlines_size`, and `saved_tgids`.

## Control Flow
- Starting cmdline or tgid recording increments a reference and registers sched wakeup, wakeup_new, and switch tracepoints when the first reference appears.
- Tracepoint probes record task info for the current/wakee or previous/next tasks.
- Command names are saved into a fixed-size cyclic buffer keyed by pid modulo `PID_MAX_DEFAULT`.
- Tgid recording writes directly into the allocated `tgid_map` when pid bounds allow.
- Seq-file iterators print non-empty saved command lines or nonzero tgid mappings.

## Dependencies
- Uses scheduler tracepoints from `trace/events/sched.h`, ftrace/tracing core helpers, ring-buffer tracing state, `trace_taskinfo_save` per-CPU flags, spinlocks, mutexes, and seq_file.
- Memory allocation uses page-order allocations for command buffers and `kvzalloc` for the tgid map.

## Integration Points
- Other tracers call the exported record-start/stop helpers when they need stable task names or tgids in trace output.
- Wakeup and context-switch tracepoints feed metadata into tracing even when the main trace event consumer is elsewhere.
- Tracefs files let user space inspect cached names and tgids.

## Risks
- Start/stop references must remain balanced or scheduler tracepoints stay registered or are unregistered too early.
- Command-name recording uses trylock in scheduler paths and can skip updates under contention.
- PID modulo mapping can collide, so lookup verifies the saved pid before returning a command.
- `tgid_map_max` publication relies on release/acquire ordering with `tgid_map`.

## Test/Build Signals
- Build depends on scheduler tracepoint symbols and tracing file operation declarations.
- Runtime signals include correct saved command names in traces, nonempty saved tgid output after enabling tgid recording, resizing `saved_cmdlines_size`, and no tracepoint registration leaks after stop.
