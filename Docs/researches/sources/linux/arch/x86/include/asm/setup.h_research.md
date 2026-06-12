# Research: sources/linux/arch/x86/include/asm/setup.h

## Purpose
Provides a declaration-heavy architecture header for boot/setup handoff data. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pt_regs`
- Functions/helpers surfaced here: `vsmp_init`, `setup_bios_corruption_check`, `early_platform_quirks`, `reserve_standard_io_resources`, `i386_reserve_resources`, `__startup_64`, `startup_64_setup_gdt_idt`, `startup_64_load_idt`, `__pi_startup_64_load_idt`, `early_setup_idt`, `x86_intel_mid_early_setup`, `x86_ce4100_early_setup`, ...
- Notable macros/constants: `_ASM_X86_SETUP_H`, `COMMAND_LINE_SIZE`, `MAXMEM_PFN`, `MAX_NONPAE_PFN`, `PARAM_SIZE`, `OLD_CL_MAGIC`, `OLD_CL_ADDRESS`, `NEW_CL_POINTER`, `LOWMEMSIZE`, `RESERVE_BRK`, `builtin_cmdline_added`
- External variables/state: `saved_video_mode`, `acpi_realmode_flags`, `boot_params`, `_text`, `_brk_end`, `__ro_after_init`

## Control Flow
The header exposes entry points such as `vsmp_init`, `setup_bios_corruption_check`, `early_platform_quirks`, `reserve_standard_io_resources`, `i386_reserve_resources` that other x86 code calls as part of its runtime path. Inline helpers like `vsmp_init`, `x86_intel_mid_early_setup`, `x86_ce4100_early_setup`, `kaslr_enabled`, `kaslr_memory_enabled` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SETUP_H`, `COMMAND_LINE_SIZE`, `MAXMEM_PFN`, `MAX_NONPAE_PFN` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `uapi/asm/setup.h`, `linux/linkage.h`, `asm/page_types.h`, `asm/ibt.h`, `linux/pfn.h`, `linux/cache.h`, `asm/bootparam.h`, `asm/x86_init.h`, `linux/kexec_handover.h`, `asm/espfix.h`, ...
- Data/type definitions referenced directly: `pt_regs`
- External state surfaced here: `saved_video_mode`, `acpi_realmode_flags`, `boot_params`, `_text`, `_brk_end`, `__ro_after_init`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Acts as the call boundary for implementation units that provide `vsmp_init`, `setup_bios_corruption_check`, `early_platform_quirks`, `reserve_standard_io_resources`.
- Shares global architecture state such as `saved_video_mode`, `acpi_realmode_flags`, `boot_params`, `_text` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pt_regs`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere setup.h is included.
- Link/build signal: providers and callers of `vsmp_init`, `setup_bios_corruption_check`, `early_platform_quirks`, `reserve_standard_io_resources` must still agree on prototypes and calling convention.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
