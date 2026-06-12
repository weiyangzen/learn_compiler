# Research: sources/linux/arch/sparc/include/uapi/asm/utrap.h

## Purpose
Exports SPARC64 user-trap (`utrap`) identifiers and handler types.

## Important APIs/Data Structures
- `UT_*` constants enumerate trap classes such as instruction/data errors, protection faults, FP exceptions, alignment faults, and trap-instruction ranges.
- `UTH_NOCHANGE` is the sentinel for leaving a handler unchanged.
- `utrap_entry_t` and `utrap_handler_t` define the user-visible entry/handler types.

## Control Flow
User-level trap registration code uses these constants to identify which trap class a handler should manage.

## Dependencies
Self-contained UAPI header.

## Integration Points
Consumed by libc or runtime support for SPARC64 user traps and by any kernel interface implementing utrap registration.

## Risks
ABI-visible numbering must remain stable. The sequential trap-instruction entries imply that userland and kernel must share the same exact mapping.

## Test/Build Signals
Build signal is exported-header compile compatibility for utrap-aware user code.
