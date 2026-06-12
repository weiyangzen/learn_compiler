# Research: sources/linux/tools/perf/util/bpf-filter.h

## Purpose
Defines the sample-filter expression structure and public API for perf's BPF sample filtering feature.

## Important APIs/Data Structures
`struct perf_bpf_filter_expr` stores list linkage, optional OR-group members, operator, term part, term id, and comparison value. `PERF_BPF_FILTER_PIN_PATH` names the BPF filesystem directory for shared pinned programs and maps. Public functions cover parsing, preparing/attaching, destroying, lost-count reading, and pin/unpin setup.

## Control Flow
The header switches between real declarations when `HAVE_BPF_SKEL` is set and inline stubs when BPF skeleton support is unavailable. The parse stub reports a user-facing build-support error; other stubs return unsupported or zero lost count.

## Dependencies
It depends on Linux list support, the generated/sample BPF skeleton UAPI header for filter terms/operators, and perf debug output for the unsupported parse message.

## Integration Points
Evsel code stores lists of `perf_bpf_filter_expr` and passes them to the runtime implementation. Setup commands use the pin/unpin APIs for shared non-root filtering.

## Risks
As with other conditional perf BPF headers, unsupported builds compile but fail only when the feature is requested. The expression structure owns group lists, so destroy logic must free both top-level and grouped expressions consistently.

## Test/Build Signals
Build should be validated in both skeleton-enabled and skeleton-disabled configurations. Runtime tests should parse simple comparisons, OR groups, unsupported terms without sample flags, and confirm stub builds return `-EOPNOTSUPP`.
