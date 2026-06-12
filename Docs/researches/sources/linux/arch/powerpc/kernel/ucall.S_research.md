# Research: sources/linux/arch/powerpc/kernel/ucall.S

## Purpose
This file provides the tiny assembly entry point for making an ultravisor call without handling return payload marshalling beyond the status register convention.

## Important APIs/Data Structures
- `_GLOBAL(ucall_norets)` defines the exported symbol.
- `sc 2` is the PowerPC ultravisor/system-call style trap instruction used here.
- `EXPORT_SYMBOL_GPL(ucall_norets)` makes the helper available to GPL-only kernel users.

## Control Flow
Callers enter `ucall_norets`, execute `sc 2` to trap into the ultravisor, then immediately `blr` back to the caller with the status left in `r3`.

## Dependencies
- Uses PowerPC assembly macros from `asm/ppc_asm.h`.
- Depends on ultravisor semantics being defined elsewhere in the architecture/firmware stack.

## Integration Points
- Intended as a low-level callable primitive for secure-VM or ultravisor-aware kernel code.
- Exported for use outside this file, so other PowerPC secure virtualization code can invoke ultravisor services without open-coding the trap sequence.

## Risks
- The ABI is intentionally minimal; any caller expecting saved registers, additional outputs, or richer error translation must implement that itself.
- Because this is privileged firmware-facing assembly, incorrect calling context can cause hard-to-debug platform failures rather than clean kernel errors.

## Test/Build Signals
- Very small, architecture-specific assembly object with one exported symbol.
- Validation is indirect: successful secure guest or ultravisor feature flows that depend on `ucall_norets` reaching firmware and returning correctly.
