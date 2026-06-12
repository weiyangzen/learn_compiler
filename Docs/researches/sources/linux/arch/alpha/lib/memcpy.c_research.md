# Research: sources/linux/arch/alpha/lib/memcpy.c

## Purpose
Provides a C implementation of `memcpy()` tuned for Alpha alignment behavior and forward-copy throughput.

## Important APIs/Data Structures
- Macros/constants such as `ALIGN_DEST_TO8_UP`, `ALIGN_DEST_TO8_DN`, `DO_REST_UP`, and `DO_REST_DN`: they shape the implementation details or calling contract.
- Exported symbols `memcpy`: visible integration points for the rest of the kernel.

## Control Flow
The routine aligns the destination, chooses an aligned or misaligned source strategy, copies machine words in the fast path, and drains remaining bytes with specialized tail macros. The macro set encodes most of the control-flow detail, so the actual function body is compact but highly structured.

## Dependencies
- Header dependencies: `linux/types.h`, `linux/export.h`, and `linux/string.h`.

## Integration Points
Exports the architecture `memcpy` symbol for the rest of the kernel and complements the assembly string/memory helpers in the same Alpha library directory.

## Risks
- The implementation is architecture-specific and often interacts with low-level CPU state, so portability and maintainability are weaker than in generic C helpers.
- The file tends to trade readability for low-level efficiency, so future modifications need careful review against the original architectural assumptions.

## Test/Build Signals
- Export visibility: `memcpy`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
