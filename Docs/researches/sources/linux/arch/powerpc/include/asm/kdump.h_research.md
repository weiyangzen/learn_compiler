# Research: sources/linux/arch/powerpc/include/asm/kdump.h

## Purpose
Defines PowerPC kdump trampoline placement and reservation constants, plus helper declarations for reserving and setting up the trampoline region.

## Important APIs/Data Structures
- `KDUMP_KERNELBASE`, `KDUMP_RESERVE_LIMIT`, `KDUMP_TRAMPOLINE_START`, `KDUMP_TRAMPOLINE_END`, and `KDUMP_MIN_TCE_ENTRIES` define the crash-kernel layout constraints.
- `reserve_kdump_trampoline()` and `setup_kdump_trampoline()` are the main hooks, with no-op fallbacks when unsupported.

## Control Flow
- Crash-dump builds compute the trampoline address range differently on PPC64 vs PPC32 because of differing translation state during trampoline setup.
- Non-static crash-dump kernels get real reserve/setup functions; other configs compile to empty inline stubs.

## Dependencies
- Depends on page layout and crash-dump configuration options.

## Integration Points
- Used by crash-kernel reservation and early kdump setup code.
- Interacts with low-memory reservation and the FWNMI area described in the comments.

## Risks
- Trampoline addresses are extremely boot-path sensitive; wrong placement can break crash-kernel entry entirely.
- PPC32 and PPC64 differ meaningfully here, so cross-architecture assumptions are dangerous.

## Test/Build Signals
- Build-time coverage is driven by `CONFIG_CRASH_DUMP` and `CONFIG_NONSTATIC_KERNEL`.
- Runtime validation needs successful crash-kernel reservation and transition into the kdump kernel.
