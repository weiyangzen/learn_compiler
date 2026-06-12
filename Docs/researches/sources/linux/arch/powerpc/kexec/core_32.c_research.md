# Research: sources/linux/arch/powerpc/kexec/core_32.c

## Purpose
This file implements the default 32-bit PowerPC machine-kexec transition path by copying relocation code into the control page and jumping through it.

## Important APIs/Data Structures
- `default_machine_kexec(struct kimage *image)` is the main implementation.
- Uses `image->head`, `image->control_code_page`, and `image->start`.
- `relocate_new_kernel` and `relocate_new_kernel_size` provide the relocation stub copied into the control page.
- `machine_kexec_prepare()` currently performs no extra checks and returns success.

## Control Flow
The function disables interrupts, masks platform interrupts, determines the control-page virtual and physical addresses, copies the relocation stub there, flushes icache over that region, and then either calls `relocate_new_kernel` directly or invokes the copied stub from the control page. The relocation code then handles the final segment placement and jump to the new kernel.

## Dependencies
- Generic kexec image structures, 32-bit cache flush helpers, interrupt masking, and relocation code defined elsewhere.

## Integration Points
- Used when `ppc_md.machine_kexec` does not override the default 32-bit behavior.
- Consumes the generic `kimage` populated by the kexec core.

## Risks
- This path executes very late with interrupts off, so incorrect addresses or icache handling usually fail as hard hangs or bad jumps.
- The direct-call special case for some platforms shows there are CPU/platform differences in how relocation must be reached.

## Test/Build Signals
- Built only on PPC32.
- Validation is successful reboot into the next kernel on platforms using the default implementation.
