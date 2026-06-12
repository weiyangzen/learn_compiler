# Research: sources/linux/arch/powerpc/perf/req-gen/_begin.h

## Purpose
Bootstraps the req-gen preprocessor framework used to generate request enums, structs, and perf attributes from declarative request description files.

## Important APIs/Data Structures
- Include guard `POWERPC_PERF_REQ_GEN_H_`.
- Stringification helpers `CAT2_STR_()`, `CAT2_STR()`, and passthrough macro `I(...)`.
- `REQ_GEN_PREFIX`, `REQUEST_BEGIN`, and `REQUEST_END` define the companion include filenames used by request description headers.

## Control Flow
- There is no runtime control flow.
- The header prepares macro utilities and symbolic include names, then leaves later request headers to include `REQUEST_BEGIN` and `REQUEST_END`.

## Dependencies
- `<linux/stringify.h>` for `__stringify`.
- The req-gen include protocol established by `_request-begin.h` and `_request-end.h`.

## Integration Points
- Included before generated request headers to normalize macro names and include paths.
- Works with `perf.h` and per-request description files that rely on `REQUEST_BEGIN`/`REQUEST_END`.

## Risks
- The framework is preprocessor-heavy; small macro-name changes can break downstream generation in non-obvious ways.
- `REQ_GEN_PREFIX` assumes the current directory layout for request headers.

## Test/Build Signals
- Build signal is successful preprocessing of generated request consumers.
- Failures usually appear as missing include expansion or undefined macro errors during compilation.
