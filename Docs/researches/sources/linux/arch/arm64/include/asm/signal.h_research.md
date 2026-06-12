# Research: sources/linux/arch/arm64/include/asm/signal.h

## Purpose
This header provides the arm64 rule for stripping pointer tags from fault addresses reported through `siginfo`.

## Important APIs/data structures
Its main export is `arch_untagged_si_addr(void __user *addr, unsigned long sig, unsigned long si_code)` and the macro alias `#define arch_untagged_si_addr arch_untagged_si_addr`.

## Control flow
The helper makes one deliberate exception: if the signal is `SIGTRAP` with `TRAP_BRKPT`, it returns the address unchanged because watchpoint/breakpoint exceptions historically expose all bits. Otherwise it strips tags via `untagged_addr(addr)`.

## Dependencies
It depends on `asm/memory.h` for `untagged_addr()` and on the UAPI signal/siginfo definitions.

## Integration points
Signal-delivery code uses this hook when populating `siginfo.si_addr`, especially on systems with tagged-address or MTE-like top-byte usage.

## Risks
This is userspace ABI behavior. Changing the exception for `SIGTRAP`/`TRAP_BRKPT` would change what debuggers and signal handlers observe. Incorrect untagging could also hide useful fault context or leak unexpected tag bits.

## Test/build signals
Validation comes from signal-delivery behavior under tagged-address and breakpoint/watchpoint scenarios. There are no explicit assertions in the header.
