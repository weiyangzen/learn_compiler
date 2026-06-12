# Research: sources/linux/tools/testing/memblock/linux/string_helpers.h

## Purpose
Provides an empty string helper header stub for the memblock simulator.

## Important APIs/data structures
Contains only the `_LINUX_STRING_HELPERS_H_` include guard and a comment explaining that `string_get_size()` is not needed by tests.

## Control flow
No control flow beyond the include guard.

## Dependencies
No direct dependencies.

## Integration points
Satisfies includes of `<linux/string_helpers.h>` from kernel code or headers pulled into the simulator.

## Risks
If future memblock simulator code actually calls string helper APIs, this stub must gain implementations or compilation will fail.

## Test/build signals
Memblock simulator compile success confirms the empty stub remains sufficient.
