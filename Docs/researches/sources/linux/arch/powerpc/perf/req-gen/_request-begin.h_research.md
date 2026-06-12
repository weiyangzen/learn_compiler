# Research: sources/linux/arch/powerpc/perf/req-gen/_request-begin.h

## Purpose
Defines the high-level request description DSL used by req-gen request files. It maps simple `REQUEST`, `__field`, `__array`, and `__count` syntax to lower-level macros carrying request metadata.

## Important APIs/Data Structures
- `REQUEST(r_contents)`: wraps one request declaration using `REQUEST_NAME`, `REQUEST_NUM`, and `REQUEST_IDX_KIND`.
- `__field`, `__array`, `__count`: inject request metadata into the lower-level macro forms `__field_`, `__array_`, `__count_`.

## Control Flow
- No runtime behavior.
- During preprocessing, a request description file includes this header so its concise DSL expands into the current generation phase defined by `perf.h`.

## Dependencies
- Requires `REQUEST_NAME`, `REQUEST_NUM`, `REQUEST_IDX_KIND`, and `I(...)` to be defined by the includer.
- Requires lower-level macros `REQUEST_`, `__field_`, `__array_`, `__count_`.

## Integration Points
- Sits at the boundary between human-authored request description files and the multiple generation passes in `perf.h`.

## Risks
- The DSL depends on a strict include protocol; missing request metadata macros will produce confusing preprocessor failures.
- Any change to request argument ordering must be coordinated with all generation passes.

## Test/Build Signals
- Build signal is successful expansion of request description files into enums/structs/attributes.
