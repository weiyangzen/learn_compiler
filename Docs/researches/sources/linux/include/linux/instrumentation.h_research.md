# Research: sources/linux/include/linux/instrumentation.h

## Purpose
Marks regions inside `noinstr` code where instrumentation is intentionally permitted for objtool validation.

## Important APIs/Data Structures
`instrumentation_begin()` and `instrumentation_end()` emit annotated NOP labels when `CONFIG_NOINSTR_VALIDATION` is enabled, otherwise they compile to empty statements.

Representative macros/constants: `__instrumentation_begin`, `instrumentation_begin`, `__instrumentation_end`, `instrumentation_end`.
Representative prototypes/inlines: `* instrumentation_begin();`; `* instrumentation_end();`; `* bar();`.

## Control Flow
Low-level code wraps allowed instrumented calls with begin/end; objtool tracks nesting and validates that instrumentation does not escape intended regions.

## Dependencies
- Direct includes: `linux/objtool.h`, `linux/stringify.h`.
- Configuration gates observed: `CONFIG_NOINSTR_VALIDATION`.

## Integration Points
Uses objtool annotations and stringify helpers, primarily in entry/RCU/lockdep-adjacent low-level code.

## Risks
Begin/end must be balanced on every control-flow path. Misplaced annotations can hide invalid instrumentation or trigger validation failures.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
