# Research: sources/linux/tools/arch/arm64/include/asm/esr.h

## Purpose
- Defines arm64 Exception Syndrome Register classes, ISS bitfields, and helper macros used by tool-side code to decode traps, aborts, debug exceptions, and system-instruction faults.

## Important APIs/Data Structures
- `ESR_ELx_EC_*` constants name exception classes from unknown traps through SError, debug, BRK, SME, MOPS, and system-register traps.
- `ESR_ELx_EC(esr)`, `ESR_ELx_ISS(esr)`, and `ESR_ELx_ISS2(esr)` extract top-level syndrome fields.
- Abort helpers such as `ESR_ELx_FSC_*`, `ESR_ELx_SET_MASK`, `ESR_ELx_WNR`, and data-abort ISS/ISS2 bits classify memory faults.
- System-instruction macros `ESR_ELx_SYS64_ISS_*` encode/decode op0/op1/op2/CRn/CRm/Rt and direction fields.
- Feature-specific groups cover WFx, xVC immediates, pointer authentication, watchpoints, breakpoints, MOPS, SME/SVE, and floating-point traps.

## Control Flow
- There is no runtime control flow; consumers combine masks and shifts to decode a captured ESR value.
- The decode path typically extracts EC first, then interprets ISS or ISS2 using the class-specific bit definitions.
- Several template macros build expected syndrome values for matching trapped instructions or fault classes.

## Dependencies
- Includes `asm/sysreg.h` for shared system-register encodings and bit helpers.
- Requires Linux bit macros such as `GENMASK`, `GENMASK_ULL`, and `UL()` from the tools include environment.

## Integration Points
- Used by arm64 KVM, perf, trace, or diagnostic tooling that needs kernel-equivalent ESR interpretation.
- System-instruction decode fields align with `sys_reg()` encodings from `sysreg.h`, allowing trapped register accesses to be mapped back to architectural register IDs.
- Abort and debug constants integrate with user-visible traces and virtualization exits that report raw ESR values.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- Architecture additions often reuse reserved EC or ISS bits; stale definitions can cause tools to label a new exception as unknown.
- Some fault status constants alias by context, such as MTE and SError values, so consumers must use the correct exception class before interpreting them.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Validation signal is correct decoding of known ESR samples in consumers and clean compile after arm64 header updates.
