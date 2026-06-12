# Research: sources/linux/arch/arm64/kernel/relocate_kernel.S

## Purpose
- Implements the kexec relocation stub that copies the next kernel image into place from a safe buffer and then jumps into it.
- Runs from specially preserved text so the copy can overwrite the old kernel image safely.

## Important APIs/Data Structures
- `arm64_relocate_new_kernel`: sole relocation entry point copied to a kexec-safe area before execution.
- Uses fields from `struct kimage` through architecture-specific offsets such as `KIMAGE_START`, `KIMAGE_HEAD`, `KIMAGE_ARCH_TTBR1`, and `KIMAGE_ARCH_DTB_MEM`.
- Relies on relocation/list-entry flags like `IND_SOURCE_BIT`, `IND_DESTINATION_BIT`, `IND_INDIRECTION_BIT`, and `IND_DONE_BIT`.

## Control Flow
- Preloads all needed `kimage` metadata before any copying occurs because the original structure may be overwritten.
- Switches to a break-before-make linear map, then iterates the kexec indirection list, tracking source pages, destination pages, and indirection blocks.
- Copies pages, cleans caches to PoC, waits for completion, invalidates instruction state, disables the MMU, and finally branches either through an EL2 soft-restart HVC path or directly to the new kernel entry at EL1.

## Dependencies
- Depends on low-level arm64 assembler macros for cache maintenance, TTBR switching, MMU disable, page copying, and kexec metadata layout.
- Integrates with the generic kexec loader and architecture-specific `struct kimage` conventions.

## Integration Points
- Used by `machine_kexec()`/arm64 kexec flow, not normal boot.
- Bridges current-kernel memory management with the next kernel’s entry protocol and DTB handoff.

## Risks
- This code executes during destructive image replacement; any address, cache, or MMU sequencing error can brick the transition.
- Because it must tolerate overwriting the old kernel image, hidden dependencies outside the copied stub region are fatal.

## Test/Build Signals
- Primarily validated by successful kexec boots.
- Build placement into `.kexec_relocate.text` and successful linkage are essential structural signals.

