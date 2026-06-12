# Research: sources/gcc/libsanitizer/tsan/tsan_symbolize.h

## Purpose
Declares the ThreadSanitizer symbolization boundary used by reporting code and embedders.

## Important APIs/Data Structures
- Key macros/constants: `TSAN_SYMBOLIZE_H`.

## Control Flow
It exposes entry/exit guards, code/data symbolization functions, a flush hook, and a helper for report-stack entry allocation. The contract is intentionally narrow because symbolization is a sensitive runtime phase.

## Dependencies
Visible source dependencies: `"tsan_defs.h"`, `"tsan_report.h"`. Important compile/runtime gates: `TSAN_SYMBOLIZE_H`.

## Integration Points
This header is included wherever TSan needs symbolized frames or locations, especially reporting and stack-printing code. It is the stable local façade over the larger `sanitizer_symbolizer` subsystem.

## Risks
The main risk is misuse of symbolization without entering the guarded state, which would reenable interceptors at the wrong time. Keeping the interface small limits that surface area.

## Test/Build Signals
As a declaration-only file, its signal is whether reporting code and symbolization code still agree on types such as `SymbolizedStack` and `ReportLocation`.
