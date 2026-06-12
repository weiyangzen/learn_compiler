# Research: sources/linux/drivers/cpufreq/powernow-k7.h

## Purpose
- Supplies AMD K7-specific MSR layout definitions used by `powernow-k7.c`.
- Centralizes the bitfield packing for FID/VID control and status register access.

## Important APIs/Data Structures
- `union msr_fidvidctl`: names fields such as `FID`, `VID`, `FIDC`, `VIDC`, and `SGTC`.
- `union msr_fidvidstatus`: names fields such as `CFID`, `MFID`, `CVID`, `SVID`, and `MVID`.

## Control Flow
- The header does not execute control flow directly.
- Its unions are read and written by `powernow-k7.c` to compose MSR transitions and inspect current/max/start VID/FID values.

## Dependencies
- Implicitly depends on the x86 MSR accessors used by the C driver.
- Assumes compiler bitfield layout matches the intended register encoding for this architecture/build.

## Integration Points
- Included directly by `powernow-k7.c`.
- Acts as the contract between the hardware register format and the cpufreq driver's transition logic.

## Risks
- Bitfield unions are compact and convenient but can be fragile if ported across unusual compiler or ABI assumptions.
- The header encodes hardware-specific semantics without extra validation; misuse in the caller would directly corrupt MSR programming.

## Test/Build Signals
- Header-only file; there is no independent registration or runtime path.
- Successful build/use is indirectly signaled by `powernow-k7.c` compiling and issuing correct MSR transactions.
