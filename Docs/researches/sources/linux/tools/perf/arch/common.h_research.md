# Research: sources/linux/tools/perf/arch/common.h

## Purpose
- Declares shared perf architecture helper APIs used outside the arch/common implementation file.

## Important APIs/Data Structures
- `perf_env__lookup_objdump(struct perf_env *env, char **path)` is declared for objdump discovery.
- `perf_env__single_address_space(struct perf_env *env)` is declared for address-space classification.
- `struct perf_env` is forward-declared to avoid including the full environment header.

## Control Flow
- This header contains declarations only.
- Include guards prevent multiple definition issues.

## Dependencies
- Depends only on `<stdbool.h>` and the eventual definition of `struct perf_env` by callers that need object contents.
- Pairs with `arch/common.c` for implementations.

## Integration Points
- Included by perf code that needs architecture-neutral helper declarations.
- Keeps the interface stable while implementation details remain in `common.c`.

## Risks
- Signature drift between this header and `common.c` would break builds.
- The forward declaration is sufficient only for pointer use.

## Test/Build Signals
- Build signal is successful inclusion by users of these helper APIs.
- No direct runtime signal; behavior is covered by `common.c` call sites.
