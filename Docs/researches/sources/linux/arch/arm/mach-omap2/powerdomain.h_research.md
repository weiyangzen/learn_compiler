# Research: sources/linux/arch/arm/mach-omap2/powerdomain.h

## Purpose
Declares the mach-omap2 powerdomain abstraction, public API, state/flag constants, and the architecture callback interface used by all OMAP powerdomain implementations.

## Important APIs/Data Structures
- State constants such as `PWRDM_POWER_OFF`, `RET`, `INACTIVE`, and `ON`, plus bitmask helpers like `PWRSTS_OFF_RET_ON`.
- `struct powerdomain` describes a domain’s register location, supported states, memory-bank capabilities, linked clockdomains, runtime counters, and optional debug timing data.
- `struct pwrdm_ops` defines the low-level backend contract for state programming, reads, save/restore, and transition waiting.
- Declares all major framework APIs and SoC-specific initialization entry points.

## Control Flow
- Header-only, but it defines the contracts that drive registration and control flow in `powerdomain.c` and the SoC data files.

## Dependencies
- Uses Linux list and spinlock primitives and forward-declares `clockdomain` and `voltagedomain`.

## Integration Points
- Included by every PM/powerdomain source in this subset.
- Serves as the common contract between data-only powerdomain descriptions and backend implementations.

## Risks
- The structure is large and semantically dense; partial initialization or mismatched masks in data files can create runtime-only failures.
- Public API breadth means signature or semantic changes have repo-wide impact inside mach-omap2.

## Test/Build Signals
- Build signal is successful compilation of all consumers.
- Runtime confidence comes from correct operation of the powerdomain framework and SoC PM backends.
