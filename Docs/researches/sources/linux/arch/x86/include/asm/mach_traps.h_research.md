# Research: sources/linux/arch/x86/include/asm/mach_traps.h

## Purpose
Provides the default machine-specific helpers for reading and reasserting NMI reason state on x86.

## Important APIs/Data Structures
- `NMI_REASON_*` constants describe the legacy port-`0x61` bits used to classify SERR and IOCHK NMIs.
- `default_get_nmi_reason()` reads the current reason byte.
- `reassert_nmi()` toggles RTC/NMI registers to reassert the edge.

## Control Flow
- NMI reason collection is a direct read from port `0x61`.
- `reassert_nmi()` preserves CMOS lock ownership if necessary, flips the NMI-related RTC index registers through ports `0x70`/`0x71`, and then restores the prior state.

## Dependencies
- Depends on `asm/mc146818rtc.h` for the CMOS lock helpers and RTC access discipline.

## Integration Points
- Used by generic x86 trap and NMI handling paths when platform code does not override the default behavior.

## Risks
- The helper directly manipulates legacy RTC and NMI ports; it must cooperate with the CMOS locking rules or it can corrupt concurrent RTC access.
- NMI reason reporting on this hardware is inherently coarse and platform-dependent.

## Test/Build Signals
- The include guard and comments mark this as the default machine trap helper implementation.
- Successful NMI handling on legacy platforms depends on these port operations remaining correct.
