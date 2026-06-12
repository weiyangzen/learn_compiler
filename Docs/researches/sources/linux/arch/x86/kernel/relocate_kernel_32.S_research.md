# Research: sources/linux/arch/x86/kernel/relocate_kernel_32.S

## Purpose
- Supplies the 32-bit low-level relocation stub used by kexec to copy the next kernel into place, optionally preserve context, and jump into the new image.

## Important APIs/Data Structures
- Entrypoint `relocate_kernel`.
- Local helper routines `identity_mapped`, `virtual_mapped`, and `swap_pages`.
- Control-page scratch offsets such as `ESP`, `CR0`, `CR3`, `CR4`, `CP_VA_CONTROL_PAGE`, `CP_PA_PGD`, `CP_PA_SWAP_PAGE`, `CP_PA_BACKUP_PAGES_MAP`.

## Control Flow
- `relocate_kernel` saves callee state and control registers into the control page, records relocation metadata, switches to the destination page tables, installs a temporary physical stack, and jumps into the identity-mapped copy of itself.
- `identity_mapped` normalizes CR0/CR4 state, flushes TLBs, swaps/copies pages through `swap_pages`, and either zeroes most registers and returns into the new kernel or, for preserve-context kexec, calls the purgatory/start address and later reconstructs enough state to jump back.
- `virtual_mapped` restores saved CR state and stack/register context before returning to the caller when preserve-context mode was used.
- `swap_pages` walks the indirection page format, tracking destination/source/indirection/done markers and performing page copies or swaps via the swap page.

## Dependencies
- Depends on kexec control-page layout, x86 control registers, and the indirection-page protocol defined by the x86 kexec implementation.

## Integration Points
- Called from the x86 kexec path after the relocation code/data have been copied into the control page.
- Must remain position-independent and callable like a C function because higher-level code treats it as relocatable executable data.

## Risks
- Any CR0/CR3/CR4 or stack mistake here breaks boot handoff immediately and often silently.
- Self-modifying/copying behavior relies on serializing TLB reloads and on precise scratch-page usage.
- Preserve-context mode is more complex because it must support both forward entry and jump-back state reconstruction.

## Test/Build Signals
- Build-time signal is mostly successful assembly plus linkage into kexec control code.
- Runtime validation comes only from successful 32-bit kexec and kexec-jump transitions.

