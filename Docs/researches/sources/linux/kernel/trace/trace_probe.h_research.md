# Research: sources/linux/kernel/trace/trace_probe.h

## Purpose
`trace_probe.h` is the shared contract for probe-based dynamic tracing. It defines parser limits, fetch instruction opcodes, fetch types, probe argument/event structures, trace-probe lifecycle APIs, parse-context state, error codes, and helper macros used by probe implementations.

## Important APIs/Data Structures
- Limits include `MAX_TRACE_ARGS`, `MAX_ARGSTR_LEN`, `MAX_ARRAY_LEN`, `MAX_ARG_NAME_LEN`, `MAX_STRING_SIZE`, and `MAX_PROBE_EVENT_SIZE`.
- `enum fetch_op` and `struct fetch_insn` define the compact instruction language used to load, dereference, store, modify, and iterate probe values.
- `struct fetch_type` describes exposed types, sizes, signedness, string status, print callbacks, trace format strings, and format-file type names.
- `struct probe_arg`, `struct probe_entry_arg`, `struct trace_probe_event`, and `struct trace_probe` form the core metadata for one dynamic probe and its event group.
- `struct traceprobe_parse_context` carries event/BTF/probe-location state across recursive argument parsing.
- Inline helpers manage data-location fields, probe flags, event-call access, sibling lists, and argument-location classification.
- The `ERRORS` macro defines the shared parser and creation diagnostic catalog.

## Control Flow
- Probe-specific code allocates a `struct trace_probe` with trailing `args[]`, calls `trace_probe_init()`, parses arguments through `traceprobe_parse_probe_arg()`, sets print formats/fields, and registers the event call.
- At runtime, fast-path probe handlers use the parsed `probe_arg.code` instruction arrays plus helper templates to populate trace entries.
- Event file enablement is tracked through `TP_FLAG_TRACE` and `TP_FLAG_PROFILE`, with list links recording enabled tracefs files.

## Dependencies
- Includes tracing core headers, trace output APIs, perf event types, BTF, kprobe interfaces, ptrace/register access, tracefs, uaccess, and architecture word-size definitions.
- Conditional declarations depend on `CONFIG_KPROBE_EVENTS`, `CONFIG_HAVE_FUNCTION_ARG_ACCESS_API`, and `CONFIG_PERF_EVENTS`.

## Integration Points
- Included by common code in `trace_probe.c` and by dynamic event implementations that create concrete kprobe, uprobe, eprobe, and fprobe events.
- The structures declared here bridge parser state, trace event registration, tracefs files, perf consumers, and probe execution code.
- Data-location helpers follow trace-event `__data_loc` conventions so string fields integrate with normal trace event formatting.

## Risks
- Structure layout and flag semantics are shared across multiple probe implementations; incompatible edits can break several event types at once.
- Error-code order is tied to the text table in `trace_probe.c`; additions must preserve correct mapping.
- `MAX_*` constants bound ABI-visible behavior and memory accounting.
- Inline flag updates mix release/acquire access with plain mutation; call sites must honor the expected synchronization.

## Test/Build Signals
- Compile-time failures in any probe event implementation indicate contract drift.
- Dynamic event parser tests, tracefs `format` file inspection, and perf/BPF probe use are primary runtime signals.
- Configuration matrix builds are important because several APIs are stubs or unavailable under different kernel options.
