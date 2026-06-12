# Research: sources/linux/arch/x86/kernel/asm-offsets.c

## Purpose
This file generates architecture-specific structure offsets and sizes consumed by x86 assembly code. It is not runtime logic; it exists so the build can derive authoritative constants from C layouts rather than duplicating them manually in assembly headers.

## Important APIs/Data Structures
- `common()`: emits offsets/sizes using `OFFSET()`, `DEFINE()`, and `BLANK()`.
- Includes either `asm-offsets_32.c` or `asm-offsets_64.c` depending on `CONFIG_X86_32`, so the generated output is architecture-width specific.
- Covered structures include `cpuinfo_x86`, `task_struct`, `pbe`, `sigcontext_32`, `sigframe_ia32`, Xen `vcpu_info`, `tdx_module_args`, `boot_params`, `pt_regs`, `tlb_state`, `cpu_entry_area`, `tss_struct`, and optionally `aria_ctx`.

## Control Flow
When compiled in the special `COMPILE_OFFSETS` mode, the build system compiles this file to raw assembly text. `common()` emits a linear sequence of `OFFSET()` and `DEFINE()` records for shared x86 structures. Width-specific entries come from the included `asm-offsets_32.c` or `asm-offsets_64.c`. A post-processing build step then extracts those emitted constants into generated headers or assembly include content.

## Dependencies
- Kernel kbuild offset machinery from `<linux/kbuild.h>`.
- Core scheduler, interrupt, suspend, crypto, boot parameter, TDX, signal frame, and processor structure definitions.
- Optional Xen definitions gated by `CONFIG_XEN`.

## Integration Points
- Feeds x86 entry code, context switch code, suspend/resume assembly, signal delivery assembly, boot/compressed code, and TDX assembly with layout constants.
- The include of `asm-offsets_32.c` or `asm-offsets_64.c` means this file is the top-level driver for both width-specific generators.

## Risks
- Any wrong or stale offset would break low-level assembly in ways that are often catastrophic and hard to debug.
- Because this is generated build metadata, errors may surface only as boot failures or subtle register/stack corruption in assembly paths.
- Conditional content means config mismatches can silently omit needed constants.

## Test/Build Signals
- Primary signal is successful execution of the asm-offset generation step during kernel build.
- Secondary validation is successful assembly/link of x86 low-level code that includes the generated constants.
- There are no direct runtime tests here; failures show up indirectly in boot, interrupt, signal, or suspend/entry paths.
