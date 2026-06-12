# Research: sources/linux/arch/s390/include/uapi/asm/types.h

## Purpose
This header defines a few s390-specific primitive UAPI types that sit on top of the generic integer model, most notably the 128-bit vector register container.

## Important APIs/data structures
It includes `<asm-generic/int-ll64.h>` and adds `addr_t`, `saddr_t`, and `__vector128`. `__vector128` is a packed/aligned union-like struct exposing both `high/low` 64-bit halves and a four-element `__u32` array view.

## Control flow
There is no executable logic. Other headers include this file to obtain a canonical representation for s390 address-like values and vector-register payloads.

## Dependencies
The explicit dependency is `<asm-generic/int-ll64.h>`. The `__ASSEMBLER__` guard hides the C typedefs from assembly sources.

## Integration points
This type layer feeds signal-frame headers, ptrace register layouts, vector-register save areas, and any other ABI surface that needs to move s390 vector state across the user/kernel boundary.

## Risks
`__vector128` is layout-sensitive and used in other ABI structs. Any alignment or packing change would ripple into signal, ptrace, and context-management interfaces. Consumers must also not assume native compiler vector types are layout-compatible with this explicit struct.

## Test/build signals
There are no direct tests. Build confidence comes from stable inclusion and from dependent ABI structs retaining expected sizes and offsets.
