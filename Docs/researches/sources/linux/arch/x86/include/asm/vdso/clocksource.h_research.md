# Research: sources/linux/arch/x86/include/asm/vdso/clocksource.h

## Purpose
This header enumerates the x86 clocksource modes that the vDSO time code can support and advertises Hyper-V clock support to generic vDSO infrastructure.

## Important APIs/data structures
- `VDSO_ARCH_CLOCKMODES` expands to the architecture-supported mode list: `VDSO_CLOCKMODE_TSC`, `VDSO_CLOCKMODE_PVCLOCK`, and `VDSO_CLOCKMODE_HVCLOCK`.
- `HAVE_VDSO_CLOCKMODE_HVCLOCK` is a capability macro that signals Hyper-V clockmode support.

## Control flow
There is no executable logic here. Consumers include this header so generic vDSO code can compile architecture-specific switch tables or validation logic against the declared list of clock modes.

## Dependencies
- This header assumes the `VDSO_CLOCKMODE_*` enum or macro names are defined by surrounding generic vDSO time code.
- It has no direct includes and works purely through the preprocessor.

## Integration points
- Included by vDSO timing code that needs the x86-specific set of hardware or paravirtual clock backends.
- The Hyper-V capability macro integrates with generic code paths that optionally compile `HVCLOCK` support.

## Risks
- If the mode list diverges from the actual implementations in x86 vDSO timing code, generic code may advertise unsupported clocks or omit supported ones.
- This file is tiny, so semantic errors are more likely to be integration mismatches than local syntax issues.

## Test/build signals
- Build signal: generic vDSO time code should compile with these mode names resolved.
- Runtime signal: user-space time reads through the vDSO should select among TSC, pvclock, and Hyper-V clock only when the backend implementation exists and is valid.
