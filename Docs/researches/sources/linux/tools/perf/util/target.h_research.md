# Research: sources/linux/tools/perf/util/target.h

## Purpose
Defines the compact target-selection contract shared by perf commands: PID, TID, CPU, BPF, inheritance, mmap, and delayed-start options.

## Important APIs/Data Structures
- Primary symbols visible in this file: target, target_errno, target__validate(), parse_uid(), target__strerror(), target__has_task(), target__has_cpu(), target__none(), target__enable_on_exec(), target__has_per_thread(), target__uses_dummy_map().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Consumers fill struct target from command-line options, call validation/string-error helpers implemented elsewhere, then use the inline predicates to choose event enablement and map allocation policy.

## Dependencies
- Direct includes observed in the file: <stdbool.h>, <sys/types.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
It is read by recording, stat, top, and trace setup code whenever a command must decide between task, CPU, system-wide, per-thread, or dummy-map collection.

## Risks
The inline predicates encode precedence rules; changing one can silently alter command-line conflict handling or whether dummy thread maps are synthesized.

## Test/Build Signals
- Exercise mutually exclusive target combinations, enable-on-exec behavior for launched workloads, and dummy-map decisions for task-only and system-wide per-thread modes.
- Review build matrix coverage because this file contains preprocessor-gated paths.
