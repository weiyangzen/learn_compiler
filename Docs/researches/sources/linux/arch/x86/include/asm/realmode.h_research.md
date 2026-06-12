# Research: sources/linux/arch/x86/include/asm/realmode.h

## Purpose
Provides a declaration-heavy architecture header for early boot or kexec transition code. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `real_mode_header`, `trampoline_header`
- Functions/helpers surfaced here: `reserve_real_mode`, `load_trampoline_pgtable`, `init_real_mode`, `real_mode_size_needed`, `set_real_mode_mem`
- Notable macros/constants: `_ARCH_X86_REALMODE_H`, `TH_FLAGS_SME_ACTIVE_BIT`, `TH_FLAGS_SME_ACTIVE`
- External variables/state: `real_mode_header`, `real_mode_blob_end`, `initial_code`, `initial_stack`, `initial_vc_handler`, `trampoline_lock`, `real_mode_blob`, `real_mode_relocs`, `startup_32_smp`, `boot_gdt`, ...

## Control Flow
The header exposes entry points such as `reserve_real_mode`, `load_trampoline_pgtable`, `init_real_mode` that other x86 code calls as part of its runtime path. Inline helpers like `real_mode_size_needed`, `set_real_mode_mem` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ARCH_X86_REALMODE_H`, `TH_FLAGS_SME_ACTIVE_BIT`, `TH_FLAGS_SME_ACTIVE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`, `asm/io.h`
- Data/type definitions referenced directly: `real_mode_header`, `trampoline_header`
- External state surfaced here: `real_mode_header`, `real_mode_blob_end`, `initial_code`, `initial_stack`, `initial_vc_handler`, `trampoline_lock`, `real_mode_blob`, `real_mode_relocs`, ...

## Integration Points
- Acts as the call boundary for implementation units that provide `reserve_real_mode`, `load_trampoline_pgtable`, `init_real_mode`.
- Shares global architecture state such as `real_mode_header`, `real_mode_blob_end`, `initial_code`, `initial_stack` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `real_mode_header`, `trampoline_header`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere realmode.h is included.
- Link/build signal: providers and callers of `reserve_real_mode`, `load_trampoline_pgtable`, `init_real_mode` must still agree on prototypes and calling convention.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
