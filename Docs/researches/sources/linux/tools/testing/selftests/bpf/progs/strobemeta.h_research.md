# Research: sources/linux/tools/testing/selftests/bpf/progs/strobemeta.h

## Purpose

This header contains the reusable Strobelight metadata BPF program: it defines metadata layouts, BPF maps, TLS-location decoding, metadata readers, and the raw tracepoint handler that emits sampled stack and metadata records.

## Important APIs/Data Structures

- Functions/program labels: `read_int_var`, `read_str_var`, `read_map_var`, `read_var_callback`, `on_event`.
- BPF helpers/kfunc calls: `bpf_probe_read_user`, `bpf_probe_read_user_str`, `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_loop`, `bpf_get_current_comm`, `bpf_ktime_get_ns`, `bpf_get_current_task`, `bpf_get_stackid`, `bpf_perf_event_output`.
- Map definitions: `samples (BPF_MAP_TYPE_PERF_EVENT_ARRAY)`, `stacks_0 (BPF_MAP_TYPE_STACK_TRACE)`, `stacks_1 (BPF_MAP_TYPE_STACK_TRACE)`, `sample_heap (BPF_MAP_TYPE_PERCPU_ARRAY)`, `strobemeta_cfgs (BPF_MAP_TYPE_PERCPU_ARRAY)`.
- Important structs/types referenced or declared include `task_struct`, `strobe_value_header`, `with`, `strobe_value_generic`, `strobe_value_int`, `strobe_value_str`, `strobe_value_map`, `strobe_map_raw`, `strobe_map_entry`, `strobe_value_loc`, `strobemeta_cfg`, `strobe_map_descr`, `strobemeta_payload`, `strobelight_bpf_sample`, `tcbhead`, `tls_index`, `read_var_ctx`, `pt_regs`.
- Compile-time configuration/macros visible in the file include `TASK_COMM_LEN=16`, `PERF_MAX_STACK_DEPTH=127`, `STROBE_TYPE_INVALID=0`, `STROBE_TYPE_INT=1`, `STROBE_TYPE_STR=2`, `STROBE_TYPE_MAP=3`, `STACK_TABLE_EPOCH_SHIFT=20`, `STROBE_MAX_STR_LEN=1`, `STROBE_MAX_CFGS=32`, `READ_MAP_VAR_PAYLOAD_CAP=\`, `STROBE_MAX_PAYLOAD=\`, `TLS_NOT_SET=-1`.
- Global state used as selftest signals includes `value`, `key`, `val`, `tag`.

## Control Flow

- `on_event` runs from the raw tracepoint, captures timestamp, comm, pid, and stack IDs, then looks up the current metadata configuration and per-CPU sample buffer.
- Metadata readers walk configured integer/string/map locations, resolve TLS addresses, copy user memory with probe-read helpers, and compact strings/maps into the payload before `bpf_perf_event_output` emits the sample.
- When `USE_BPF_LOOP` is enabled by a wrapper, iteration can be delegated to `bpf_loop`; otherwise the header uses bounded loops or unroll-control macros selected by the wrapper.

## Dependencies

- Direct includes: `stdint.h`, `stddef.h`, `stdbool.h`, `linux/bpf.h`, `linux/ptrace.h`, `linux/sched.h`, `linux/types.h`, `bpf/bpf_helpers.h`, `bpf_compiler.h`.
- Runtime helper/kfunc dependencies: `bpf_probe_read_user`, `bpf_probe_read_user_str`, `bpf_get_current_pid_tgid`, `bpf_map_lookup_elem`, `bpf_loop`, `bpf_get_current_comm`, `bpf_ktime_get_ns`, `bpf_get_current_task`, `bpf_get_stackid`, `bpf_perf_event_output`.

## Integration Points

- Libbpf discovers this file through its section names: `.maps`, `raw_tracepoint/kfree_skb`, `license`.
- User-space tests can configure or inspect map state through `samples (BPF_MAP_TYPE_PERF_EVENT_ARRAY)`, `stacks_0 (BPF_MAP_TYPE_STACK_TRACE)`, `stacks_1 (BPF_MAP_TYPE_STACK_TRACE)`, `sample_heap (BPF_MAP_TYPE_PERCPU_ARRAY)`, `strobemeta_cfgs (BPF_MAP_TYPE_PERCPU_ARRAY)`.
- Integrates with the Strobelight selftest by sharing `strobemeta.h` between several capacity/loop strategy wrappers.

## Risks

- Metadata bounds are controlled by compile-time macros; increasing map/string counts can exceed verifier instruction, stack, or loop limits.
- User-memory reads and TLS address calculation must remain guarded so invalid application pointers do not make the program unverifiable.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: perf-event samples should contain stack IDs and compact metadata matching the configured integer/string/map capacities.
