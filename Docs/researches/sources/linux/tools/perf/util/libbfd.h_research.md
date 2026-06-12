# Research: sources/linux/tools/perf/util/libbfd.h

## Purpose
Declares the optional libbfd integration surface and provides stub implementations when libbfd support is disabled.

## Important APIs/Data Structures
When `HAVE_LIBBFD_SUPPORT` is set, declares addr2line, DSO cache cleanup, disassembly, build-id, debuglink, and BPF disassembly APIs. Otherwise inline stubs return `-1` or do nothing.

## Control Flow
Callers can invoke libbfd helpers conditionally or unconditionally and get predictable failure when the feature is not built. DSO cleanup hooks can call the free helper regardless of support.

## Dependencies
Depends on perf types (`u64`, build_id, dso, symbol, annotate_args, inline_node) and configuration macros.

## Integration Points
Provides a stable optional backend contract for symbolization and annotation code.

## Risks
Disabled stubs make feature absence look like generic failure, so callers should report capability clearly. Signatures must stay aligned with `libbfd.c` to avoid build-only regressions in one configuration.

## Test/Build Signals
Build must pass both with and without `HAVE_LIBBFD_SUPPORT`. Runtime validation should confirm graceful fallback when disabled and full addr2line/disassembly/build-id behavior when enabled.
