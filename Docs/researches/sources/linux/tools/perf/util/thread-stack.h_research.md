# Research: sources/linux/tools/perf/util/thread-stack.h

## Purpose
Declares the call-return synthesis API and the data structures passed to consumers of synthesized call/return pairs.

## Important APIs/Data Structures
- Primary symbols visible in this file: thread, comm, ip_callchain, symbol, dso, perf_sample, addr_location, call_path, call_return, call_return_processor, call_path_root, branch_stack, thread_stack__event(), thread_stack__set_trace_nr(), thread_stack__sample(), thread_stack__sample_late(), thread_stack__br_sample(), thread_stack__br_sample_late().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Callers feed branch events or samples into thread_stack__event/process, request late callchain/branch-stack materialization, then flush/free state at thread or session teardown.

## Dependencies
- Direct includes observed in the file: <sys/types.h>, <linux/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by thread objects, call-path storage, scripting/export paths, and analysis modes that reconstruct control flow from branch samples.

## Risks
The flag bits are part of downstream interpretation; changing struct call_return fields affects database export and callers that depend on parent IDs.

## Test/Build Signals
- Compile all LBR-enabled users and run branch-stack callgraph scenarios that validate CALL_RETURN_NO_CALL, NO_RETURN, and NON_CALL flags.
- Review build matrix coverage because this file contains preprocessor-gated paths.
