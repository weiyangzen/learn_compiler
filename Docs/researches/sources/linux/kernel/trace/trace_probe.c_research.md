# Research: sources/linux/kernel/trace/trace_probe.c

## Purpose
`trace_probe.c` implements the common runtime and parser support for probe-based dynamic trace events. It is shared by kprobes, uprobes, eprobes, and fprobes to parse user probe argument syntax, build fetch instruction programs, register trace event calls, define event fields, produce print formats, and manage trace-probe event lifetimes.

## Important APIs/Data Structures
- Fetch type support is centered on `probe_fetch_types`, `find_fetch_type()`, and the generated `print_type_*()` helpers for integer, character, string, and symbol output.
- User-facing parser APIs include `traceprobe_parse_event_name()`, `traceprobe_parse_probe_arg()`, `traceprobe_expand_meta_args()`, `traceprobe_expand_dentry_args()`, `traceprobe_update_arg()`, and `traceprobe_finish_parse()`.
- Probe lifecycle APIs include `trace_probe_init()`, `trace_probe_cleanup()`, `trace_probe_append()`, `trace_probe_unlink()`, `trace_probe_register_event_call()`, `trace_probe_add_file()`, and `trace_probe_remove_file()`.
- Formatting APIs include `traceprobe_set_print_fmt()`, `traceprobe_define_arg_fields()`, and `trace_probe_print_args()`.
- Error reporting uses `trace_probe_log`, `trace_probe_log_init()`, `trace_probe_log_set_index()`, and `__trace_probe_log_err()` to reconstruct command text and place parser diagnostics.
- With BTF support enabled, helper logic maps function prototypes, argument names, nested fields, bitfields, and string-like pointer/array types into fetch instructions.

## Control Flow
- Command creation starts in `trace_probe_create()`, which splits a raw command and delegates to a probe-specific creation callback.
- Each argument passes through name handling, type parsing, recursive fetch expression parsing, BTF refinement where available, and final fetch-instruction construction.
- Fetch expressions can load registers, stack values, return values, immediates, file offsets, stored entry data, BTF fields, and trace-event arguments, then dereference, store, apply bitfield modifiers, and loop over arrays.
- Event setup allocates a `trace_probe_event`, binds it to a `trace_event_call`, registers it under `event_mutex`, and later links tracefs event files with RCU-protected `event_file_link` nodes.
- Print format generation is two-pass: first calculating length, then writing the final `print_fmt` used by trace event output.

## Dependencies
- Includes `trace_btf.h` and `trace_probe.h`, and relies heavily on tracing core symbols such as `ftrace_events`, `trace_add_event_call()`, `trace_define_field()`, and `tracing_log_err()`.
- Uses kallsyms for deferred symbol resolution, BTF APIs for typed argument expansion, kernel string/user-copy helpers through lower-level fetch helpers, and `dyn_event_ops_mutex` for serialized command diagnostics.
- Conditional behavior depends on `CONFIG_PROBE_EVENTS_BTF_ARGS`, `CONFIG_HAVE_FUNCTION_ARG_ACCESS_API`, `CONFIG_PERF_EVENTS`, kprobe/uprobe support, and architecture register/argument access support.

## Integration Points
- Kprobe, uprobe, eprobe, and fprobe event implementations consume this file to avoid duplicating argument parsing and event metadata construction.
- The fetch programs produced here are executed by probe-specific fast paths through helpers from `trace_probe_tmpl.h`.
- Event fields and print formats become the tracefs event ABI under tracing event directories and are also visible to perf/BPF consumers when probe profiling is enabled.

## Risks
- Parser behavior is a user-visible ABI; changes to argument syntax, reserved names, type names, or error positioning can break scripts.
- Fetch-instruction bounds are tight (`FETCH_INSN_MAX`), so new fetch forms must preserve overflow checks.
- BTF-driven field parsing must keep pointer, array, bitfield, and string semantics aligned with actual kernel type information.
- Event-size accounting must stay correct because dynamic strings and arrays share a fixed trace-record budget.
- Deferred kallsyms resolution can fail if symbol names are ambiguous, missing, or changed after parse time.

## Test/Build Signals
- Build coverage depends on combinations of kprobe/uprobe/eprobe/fprobe, BTF, perf, and function-argument-access configuration.
- Runtime signals include successful creation of dynamic events, correct tracefs `format` and `print_fmt` output, accurate parser diagnostics, and successful printing of scalar/string/array fields.
- Existing ftrace selftests and dynamic event tests are likely to catch event registration, parser, and fetch regression paths.
