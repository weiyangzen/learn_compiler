# Research: sources/llvm-project/lldb/source/Plugins/Trace/intel-pt/DecodedThread.h

## Purpose
Declares the core in-memory representation of a decoded Intel PT thread. It models instructions, trace events, decoding errors, timestamps, CPU changes, sync points, and statistics in a form consumable by LLDB's trace cursor API.

## Important APIs/data structures
- `IntelPTError`: `llvm::ErrorInfo` subclass for libipt failures.
- `DecodedThread`: `enable_shared_from_this` container for decoded items.
- `TSCRange` and `NanosecondsRange`: maximal ranges associated with identical raw or converted timing values.
- `EventsStats` and `ErrorStats`: aggregate counts for reporting.
- Public accessors for item count/kind, errors, events, CPU, sync point offset, timing ranges, instruction addresses, stats, and memory usage.

## Control flow
Producers notify sparse metadata changes and append items during decoding. Consumers navigate by index and ask for per-index data. Timing ranges are stored as maps from first item index to range descriptors, allowing efficient lookup of the most recent applicable metadata.

## Dependencies
Includes libipt `pt_insn`, LLDB trace target APIs, Intel PT GDB remote packet timing conversion types, LLVM error support, and standard containers/variants.

## Integration points
Owned and cached by `ThreadDecoder`; populated by `LibiptDecoder`; read by `TraceCursorIntelPT` and trace info commands. It is the main contract between low-level libipt decoding and generic LLDB trace presentation.

## Risks
The storage uses a compact variant without type-safe public item wrappers, so callers must check item kind before reading kind-specific data. Timing interpolation uses pointers between map values (`next_range`), so mutations after pointer assignment must preserve map node stability.

## Test/build signals
Compile-time signals include availability of libipt headers and LLDB trace enums. Functional tests should exercise appending all item kinds, timing/cpu metadata lookup before and after changes, and error/event stats.
