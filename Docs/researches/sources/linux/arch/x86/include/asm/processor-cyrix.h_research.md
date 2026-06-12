# Research: sources/linux/arch/x86/include/asm/processor-cyrix.h

## Purpose
Provides the Cyrix/NSC indexed-register wrappers built on the generic PC configuration-register accessors.

## Important APIs/Data Structures
- `getCx86()` forwards to `pc_conf_get()` and `setCx86()` forwards to `pc_conf_set()`.
- The comment documents the required 0x22-then-0x23 access order and explains why these helpers are inline functions rather than macros.

## Control Flow
The flow is intentionally trivial so callers cannot accidentally reorder indexed-register access around macro expansion.

## Dependencies
- Includes: `<asm/pc-conf-reg.h>`.
- Callable surface visible from this header includes `pc_conf_get`, `pc_conf_set`.

## Integration Points
- Used by Cyrix/NSC processor-specific setup code that needs typed access to the indexed config-register space.

## Risks
- Losing the enforced call sequencing would risk touching the wrong indexed register on affected CPUs.

## Test/Build Signals
- Compile-time coverage is enough unless supporting legacy Cyrix/NSC hardware paths.
