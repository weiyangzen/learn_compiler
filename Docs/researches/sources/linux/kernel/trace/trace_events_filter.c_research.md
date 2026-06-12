# Research: sources/linux/kernel/trace/trace_events_filter.c

## Purpose

`trace_events_filter.c` implements generic trace event filtering. It parses textual filter expressions, validates them against event field metadata, compiles them into a small forward-branching predicate program, evaluates that program against trace records, manages filter lifetimes with RCU-safe delayed freeing, and exposes helpers for per-event, subsystem-wide, and perf event filters.

The file supports numeric comparisons, equality, bitwise-and tests, string and glob matching, CPU and cpumask predicates, function-address predicates, common synthetic fields such as current CPU and current task command, and a startup self-test for logical short-circuit behavior.

## Important APIs and Data Structures

- `enum filter_op_ids` defines supported operators: glob match `~`, equality/inequality, relational comparisons, and bitwise `&`.
- `enum filter_pred_fn` enumerates executable predicate implementations for integer sizes/signs, cpumasks, strings, dynamic strings, user/kernel string pointers, current CPU, current command, function ranges, and self-test probes.
- `struct filter_pred` represents one parsed predicate. It stores the event field, byte offset, operator, comparison value(s), regex or cpumask data, negation flag, and selected predicate function number.
- `struct prog_entry` represents one instruction in the compiled filter program. It contains the predicate, the branch condition, and the forward branch target.
- `struct filter_parse_error` records the last parser error and character position for user-visible diagnostics.
- `filter_match_preds()` is the exported runtime evaluator. It returns true when no filter or no program is installed, otherwise it executes predicates and follows short-circuit branches.
- `filter_assign_type()` maps field type strings to filter categories such as dynamic string, relative dynamic string, static string, pointer string, cpumask, or other.
- `create_event_filter()` builds a filter program for one `trace_event_call`.
- `apply_event_filter()` installs or removes a per-event filter on a `struct trace_event_file`.
- `apply_subsystem_event_filter()` applies one filter expression across all events in a subsystem directory.
- `ftrace_profile_set_filter()` and `ftrace_profile_free_filter()` provide perf-event filter support under `CONFIG_PERF_EVENTS`.

## Control Flow

Filter creation starts with `create_filter()` or `create_system_filter()`. Both allocate a new `struct event_filter` and parse-error state through `create_filter_start()`, then call `process_preds()` or `process_system_preds()`.

`process_preds()` first calls `calc_stack()` to count predicates and maximum parenthesis depth while catching mismatched parentheses and unmatched quotes. It then calls `predicate_parse()`, passing `parse_pred()` as the predicate parser. On success, the compiled `struct prog_entry` array is RCU-assigned to `filter->prog`.

`predicate_parse()` performs the logical expression compilation. It scans tokens, tracks parenthesis depth and active inversion, uses a stack to handle nested `&&`, `||`, `!`, and parentheses, and emits a linear predicate program with forward-only branch targets. Later passes collapse branch chains and fold predicate inversion into `when_to_branch`. The result is designed for short-circuit evaluation without recursion.

`parse_pred()` parses one leaf expression. It finds the field name, looks up the field with `trace_find_event_field()`, recognizes optional suffixes such as `.ustring` and `.function`, identifies the operator, validates operand type, and selects a predicate function. Operand handling includes quoted strings, numeric values, `CPUS{...}` masks, function names or addresses, and the special function-trace `ip` filter behavior.

At runtime, `filter_match_preds()` reads the program pointer with raw RCU semantics and iterates entries until it reaches one of the terminal entries. Each predicate is dispatched through `filter_pred_fn_call()`. If the result matches `when_to_branch`, the evaluator jumps to the stored target, preserving short-circuit behavior. The final terminal target is the boolean result.

Per-event filter installation happens in `apply_event_filter()`. A filter string of `0` removes the active filter. Otherwise a new filter is created, then installed even on parse error so reads of the filter file can report the annotated error string. Successful filters set `EVENT_FILE_FL_FILTERED` and enable buffered event support; failed filters clear the filtered flag.

Subsystem filter installation happens in `apply_subsystem_event_filter()`. A filter string of `0` removes subsystem and per-event filters for that subsystem. Otherwise `process_system_preds()` attempts to create per-event filters for every event in the subsystem. Events that cannot parse the expression receive an error-bearing filter, and the subsystem-level filter object records the aggregate state.

Old filters are freed through delayed RCU paths. `try_delay_free_filter()`, `delay_free_filter()`, `free_filter_list_tasks()`, and `free_filter_list_work()` approximate the synchronization needed for active tracepoint users without blocking the update path in the common case. A fallback path calls `tracepoint_synchronize_unregister()` before immediate freeing.

## Dependencies

The file includes user-copy helpers, module support, character helpers, mutexes, perf events, allocation, and local tracing headers. From the listed source it depends on field metadata and event file state supplied by the event tracing core:

- `trace_find_event_field()` resolves parsed field names.
- `struct ftrace_event_field` supplies offsets, sizes, signedness, names, filter types, and string-test metadata.
- `struct event_filter`, `struct trace_event_file`, `struct trace_subsystem_dir`, and `struct event_subsystem` are manipulated as filter ownership containers.
- `EVENT_FILE_FL_FILTERED` and related trace event file flags are updated when filters are installed or removed.
- `trace_buffered_event_enable()` and `trace_buffered_event_disable()` are called when filtered state changes.
- `trace_seq` and tracing log helpers are used to build user-visible parse errors.
- `kallsyms_lookup_name()` and `kallsyms_lookup_size_offset()` back `.function` predicates.
- `cpulist_parse()`, `cpumask_*()` helpers, and `nr_cpu_ids` back CPU mask predicates.
- `glob_match()` and local regex callback selection implement string/glob comparisons.
- Perf and function tracer integration is conditional on `CONFIG_PERF_EVENTS` and `CONFIG_FUNCTION_TRACER`.

## Integration Points

- Per-event tracefs `filter` writes in `trace_events.c` call `apply_event_filter()`.
- Subsystem tracefs `filter` writes call `apply_subsystem_event_filter()`.
- Runtime event emission calls `filter_match_preds()` to decide whether a record is accepted or discarded.
- Event field definition in `trace_events.c` calls `filter_assign_type()` when classifying field types.
- Perf tracepoint filtering calls `ftrace_profile_set_filter()`, and function-trace perf filters are translated into ftrace filter/notrace regexes.
- The self-test includes `trace_events_filter_test.h` with `CREATE_TRACE_POINTS` to generate a synthetic event and raw record type for parser and evaluator validation.

## Risks

- The parser is hand-written and position-sensitive. Operator ordering matters because `<=` and `>=` must be recognized before `<` and `>`.
- Short-circuit compilation is subtle. Incorrect branch target updates in `predicate_parse()` would evaluate predicates that should be skipped or return the wrong terminal result.
- Filter lifetime is concurrent with tracepoint execution. Old filters must not be freed until tracepoint users and tasks-trace readers can no longer reach them.
- String pointer predicates dereference kernel or user pointers with nofault copy helpers and a per-CPU buffer. Failed copies intentionally return no match, but buffer allocation and context assumptions matter.
- Dynamic string and relative dynamic string predicates trust event record layout fields to locate data inside the record.
- Subsystem filters can partially apply: some events may accept the expression while others store an error filter. User-visible behavior depends on accurate aggregate diagnostics.
- Function predicates depend on kallsyms resolution and require fields of `sizeof(long)`. Unsupported operators or unresolved names produce parse failures.
- Cpumask optimizations switch single-CPU masks into scalar predicates; incorrect conversion would change semantics for equality, inequality, or bitwise-and tests.

## Test and Build Signals

- `CONFIG_FTRACE_STARTUP_TEST` enables a late init self-test, `ftrace_test_event_filter()`, that compiles many boolean expressions over fields `a` through `h`, evaluates synthetic records, and verifies both final match results and expected short-circuit skipping.
- The self-test rewrites selected predicate function numbers to `FILTER_PRED_TEST_VISITED` to detect unwanted predicate visits, making it a direct signal for logical branch correctness.
- The test emits `Testing ftrace filter: OK` when all cases pass, and prints the failed filter and expected result on failure.
- `trace_events_filter_test.h` is only included when the startup test is enabled, so build coverage of the synthetic event depends on that configuration.
- Parse failures are visible through annotated filter strings with a caret and `parse_error:` message, and also through tracing log error calls.
- Runtime validation paths include filter file reads returning `none`, subsystem filter reads returning the default global-filter message, and perf filter setup returning errors such as `-EEXIST`, `-EINVAL`, or `-ENODEV` for unsupported cases.
