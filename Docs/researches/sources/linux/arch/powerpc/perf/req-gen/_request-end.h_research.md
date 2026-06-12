# Research: sources/linux/arch/powerpc/perf/req-gen/_request-end.h

## Purpose
Ends one req-gen request description block by undefining the temporary DSL and per-request metadata macros.

## Important APIs/Data Structures
- Undefines `REQUEST`, `__field`, `__array`, `__count`.
- Undefines `REQUEST_NAME`, `REQUEST_NUM`, and `REQUEST_IDX_KIND`.

## Control Flow
- No runtime control flow.
- Used after each request block to prevent the per-request metadata from affecting later request declarations.

## Dependencies
- Pairs with `_request-begin.h` and the metadata contract expected by request description files.

## Integration Points
- Important for request-description files that declare multiple requests with different metadata values.

## Risks
- Missing cleanup would allow one request’s name/number/index-kind to leak into the next.
- Like the rest of req-gen, breakage appears at compile time with indirect macro-expansion errors.

## Test/Build Signals
- Build signal is correct generation of multiple distinct request definitions from the same description file.
