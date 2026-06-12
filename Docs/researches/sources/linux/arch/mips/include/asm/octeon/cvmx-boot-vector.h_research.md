# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-boot-vector.h

## Purpose
This header defines the ABI for Octeon’s movable boot/NMI vector table. It tells applications how to install per-core target addresses and three opaque arguments so an NMI can transfer execution into application-provided code.

## Important APIs/Data Structures
- `OCTEON_BOOT_MOVEABLE_MAGIC1` identifies the boot-vector support block installed by low-level code.
- `struct cvmx_boot_vector_element` contains `target_ptr`, `app0`, `app1`, and `app2`.
- `struct cvmx_boot_vector_element *cvmx_boot_vector_get(void);` returns the base of the 1024-entry vector table or `NULL` on failure.

## Control Flow
The header documents the runtime flow rather than implementing it: once `cvmx_boot_vector_get()` succeeds and entries are populated, an NMI on a core redirects control to that core’s `target_ptr`, preserving most GP registers while clobbering documented scratch state.

## Dependencies
- Includes `<asm/octeon/octeon.h>`.
- Depends on companion implementation code in `cvmx-boot-vector.c` and platform NMI machinery.
- Assumes MIPS CPU numbering semantics for indexing the 1024-element table.

## Integration Points
- Low-level bring-up, debug stubs, crash handlers, and other NMI-driven control-transfer paths use this ABI.
- Applications can stash context in `app0`-`app2` and read it from the NMI target code.

## Risks
- `target_ptr` must be a valid `kseg0` or `xkphys` address; a bad pointer turns NMI into an unrecoverable jump.
- The ABI documents clobbered registers, so handlers that assume full register preservation can break subtly.
- The table size and indexing are fixed externally; callers must not assume dynamic allocation or sparse numbering.

## Test/Build Signals
- Build-time signal is simple compilation and linkage against the implementation.
- Runtime validation is an NMI smoke test that confirms the right core vectors to the right target and that the application-specific argument fields survive the transition.
