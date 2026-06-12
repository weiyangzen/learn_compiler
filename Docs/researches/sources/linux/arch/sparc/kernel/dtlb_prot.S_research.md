# Research: sources/linux/arch/sparc/kernel/dtlb_prot.S

## Purpose
Implements the inline DTLB protection-fault trap strategy for SPARC64. It normalizes the fault context, handles nested trap-level cases, and routes the fault into the real software fault handler.

## Important APIs/Data Structures
- Uses MMU registers `TLB_SFSR` and `TLB_TAG_ACCESS`.
- Consumes privileged state via `%pstate` and `%tl`.
- Branches to `winfix_trampoline` and `sparc64_realfault_common`, passing `FAULT_CODE_DTLB | FAULT_CODE_WRITE`.

## Control Flow
- Clear the DTLB fault-valid state and switch to alternate/mmu globals.
- Read trap level; if `TL > 1`, branch to `winfix_trampoline` for register-window recovery.
- Otherwise load the fault address from `TLB_TAG_ACCESS`, clear context bits, and branch to `sparc64_realfault_common` for normal page-fault processing.

## Dependencies
- Depends on constants and labels supplied by the SPARC64 trap-table environment.
- Coupled to the register-window fixup path and the common real-fault handler.

## Integration Points
- Runs in the trap table for write-protection faults before the generic fault code.
- Bridges raw MMU state into the common SPARC64 page-fault machinery.

## Risks
- Trap-level handling is delicate; wrong `%tl` interpretation can recurse into broken window state.
- The handler assumes the exact MMU register semantics for clearing fault-valid state.

## Test/Build Signals
- Build-time signal is successful assembly in the trap table include path.
- Runtime signal is correct handling of write faults from user and kernel contexts without unexpected resets or recursive traps.
