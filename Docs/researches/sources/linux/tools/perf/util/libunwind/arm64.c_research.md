# Research: sources/linux/tools/perf/util/libunwind/arm64.c

## Purpose
Provides the arm64-specific libunwind ops accessor for perf's local unwinding integration.

## Important APIs/Data Structures
Defines `local_unwind_libunwind_ops`, a macro-expanded `struct unwind_libunwind_ops`, and exports `_unwind_libunwind_ops()` returning its address.

## Control Flow
The generic libunwind code asks for architecture ops through `_unwind_libunwind_ops()`; this file supplies the arm64 register mapping and accessors by including the shared local-unwind implementation with `REMOTE_UNWIND_LIBUNWIND` set to 0.

## Dependencies
Depends on `perf_regs.h`, `unwind.h`, `debug.h`, and the shared `util/libunwind/local_unwind_libunwind_ops.c` include file.

## Integration Points
Integrated into perf callchain unwinding for arm64 when libunwind support is enabled.

## Risks
The implementation is include-driven, so macro definitions and include order are critical. Register mapping must match arm64 perf register numbering or callchains will be corrupt.

## Test/Build Signals
Build signal is successful arm64 libunwind object compilation. Runtime validation is user callchain unwinding on arm64 perf samples, including leaf and deeper stack frames.
