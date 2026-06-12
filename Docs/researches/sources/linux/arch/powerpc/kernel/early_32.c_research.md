# Research: sources/linux/arch/powerpc/kernel/early_32.c

## Purpose
Implements very early 32-bit boot initialization before relocation is complete, including BSS clearing, CPU identification, and feature-based code fixups.

## Important APIs/data structures
- `notrace unsigned long __init early_init(unsigned long dt_ptr)`.
- Uses relocation-sensitive globals like `kernstart_virt_addr`, `__bss_start`, and `__bss_stop`.

## Control flow
- Computes the relocation offset and current kernel virtual base.
- If running at `KERNELBASE`, zeros the BSS using relocated pointers.
- Calls `identify_cpu(offset, mfspr(SPRN_PVR))` to activate the right `cpu_spec`.
- Calls `apply_feature_fixups()` so low-level patched instruction sections match the detected CPU.
- Returns the relocated kernel virtual address.

## Dependencies
- Depends on setup/section headers, relocation helpers, `identify_cpu()` from `cputable.c`, and feature fixup infrastructure.

## Integration points
- This is an early boot entrypoint for 32-bit PowerPC startup code.
- It bridges raw boot state to the global CPU feature model used by later C and assembly code.

## Risks
- Only relocated accesses are safe here; accidental direct references to static data would fail before relocation settles.
- CPU identification must happen before feature fixups or later low-level paths may execute the wrong instructions.

## Test/build signals
- Build signal is successful linkage into 32-bit early boot objects.
- Runtime signals are successful BSS initialization and stable progression into later boot with the correct CPU-specific fixups applied.
