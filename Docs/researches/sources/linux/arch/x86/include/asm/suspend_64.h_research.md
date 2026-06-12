# Research: sources/linux/arch/x86/include/asm/suspend_64.h

## Purpose
Provides a thin wrapper/ABI header for suspend/restore CPU context. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `saved_context`, `pt_regs`, `saved_msrs`, `desc_ptr`
- Notable macros/constants: `_ASM_X86_SUSPEND_64_H`, `loaddebug`
- External variables/state: `core_restore_code`, `restore_registers`

## Control Flow
Macro definitions such as `_ASM_X86_SUSPEND_64_H`, `loaddebug` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/desc.h`, `asm/fpu/api.h`, `asm/msr.h`
- Data/type definitions referenced directly: `saved_context`, `pt_regs`, `saved_msrs`, `desc_ptr`
- External state surfaced here: `core_restore_code`, `restore_registers`

## Integration Points
- Shares global architecture state such as `core_restore_code`, `restore_registers` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `saved_context`, `pt_regs`, `saved_msrs`, `desc_ptr`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere suspend_64.h is included.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
