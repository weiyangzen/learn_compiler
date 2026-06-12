# Research: sources/linux/arch/powerpc/perf/req-gen/_clear.h

## Purpose
Resets request-generation macros between expansion phases so the same request description file can be re-included with different semantics.

## Important APIs/Data Structures
- Undefines `__field_`, `__count_`, `__array_`, and `REQUEST_`.

## Control Flow
- No runtime control flow.
- Used as a preprocessor phase separator before redefining request-expansion macros in `perf.h`.

## Dependencies
- Assumes those macros may or may not have been defined by previous req-gen stages.

## Integration Points
- Included repeatedly by `perf.h` before enum generation, struct generation, offset assertions, and sysfs attribute generation.

## Risks
- Missing an `#undef` would allow macro definitions to leak across phases and corrupt generated output.
- Adding new req-gen primitives requires keeping this reset list synchronized.

## Test/Build Signals
- Build signal is successful repeated inclusion of request description files without macro redefinition warnings or malformed expansions.
