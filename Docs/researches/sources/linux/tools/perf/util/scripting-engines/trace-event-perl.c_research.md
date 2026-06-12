# Research: sources/linux/tools/perf/util/scripting-engines/trace-event-perl.c

## Purpose
`trace-event-perl.c` embeds a Perl interpreter as a perf script engine. It starts and stops Perl scripts, dispatches tracepoint and generic perf events into Perl callbacks, exposes symbolic/flag metadata, converts callchains to Perl data structures, and can generate a starter Perl script with handlers for known trace events.

## Important APIs/data structures
The exported object is `perl_scripting_ops`, with `.start_script`, `.flush_script`, `.stop_script`, `.process_event`, and `.generate_script`. Global `my_perl` stores the interpreter. Internal helpers include `xs_init`, metadata definition functions for symbolic and flag fields, `perl_process_callchain`, `perl_process_tracepoint`, `perl_process_event_generic`, `perl_process_event`, `run_start_sub`, `perl_start_script`, `perl_stop_script`, and `perl_generate_script`.

## Control flow
Startup allocates and constructs a Perl interpreter, builds a command line from the script and arguments, registers XS bootstrap hooks, parses/runs the script, checks `ERRSV`, and invokes optional `main::trace_begin`. For each event, `perl_process_event` updates the shared scripting context, dispatches tracepoint events by name (`system::event`) with common fields and event fields as Perl arguments, then optionally calls a generic `process_event` with packed bytes for the event, attr, sample, and raw data. Missing tracepoint handlers fall back to `main::trace_unhandled` when present. Stop invokes optional `main::trace_end`, destructs the interpreter, and frees it.

Callchain conversion resolves the sample callchain through perf symbol machinery and returns a Perl array of hash references containing IP, symbol metadata, and DSO names. Script generation enumerates libtraceevent events, writes Perl subroutines with field parameters, emits flag/symbol formatting calls, a backtrace printer, fallback handler, header printer, and a generic packed-event example.

## Dependencies
The file depends on Perl embedding APIs, libtraceevent, perf callchain/symbol/thread/map/event/evsel machinery, scripting context, and perf debug logging.

## Integration points
It plugs into perf script through `struct scripting_ops`. Generated scripts rely on `Perf::Trace::Core`, `Context`, and `Util` Perl modules under perf's script library path.

## Risks
Embedding Perl requires exact stack and reference handling. `events_defined` is local to each tracepoint call, so metadata definition may repeat rather than persist globally. Handler names are built in a fixed 256-byte buffer. Generic packed structs expose ABI/layout-sensitive bytes to Perl. Callchain resolution failure skips callchain detail but still dispatches events.

## Test/build signals
Signals include builds with Perl and libtraceevent support, `perf script -s script.pl`, generated `perf script -g perl` output, tracepoint handler dispatch, fallback `trace_unhandled`, generic `process_event`, callchain printing, and start/end callback invocation.
