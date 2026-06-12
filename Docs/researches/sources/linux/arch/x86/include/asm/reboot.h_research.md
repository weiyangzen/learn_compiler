# Research: sources/linux/arch/x86/include/asm/reboot.h

## Purpose
Provides a declaration-heavy architecture header for machine shutdown and reboot hooks. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `pt_regs`, `machine_ops`
- Functions/helpers surfaced here: `native_machine_crash_shutdown`, `native_machine_shutdown`, `nmi_shootdown_cpus`, `run_crash_ipi_callback`
- Notable macros/constants: `_ASM_X86_REBOOT_H`, `MRR_BIOS`, `MRR_APM`
- External variables/state: `machine_ops`, `crashing_cpu`

## Control Flow
The header exposes entry points such as `native_machine_crash_shutdown`, `native_machine_shutdown`, `nmi_shootdown_cpus`, `run_crash_ipi_callback` that other x86 code calls as part of its runtime path. Macro definitions such as `_ASM_X86_REBOOT_H`, `MRR_BIOS`, `MRR_APM` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/kdebug.h`
- Data/type definitions referenced directly: `pt_regs`, `machine_ops`
- External state surfaced here: `machine_ops`, `crashing_cpu`

## Integration Points
- Acts as the call boundary for implementation units that provide `native_machine_crash_shutdown`, `native_machine_shutdown`, `nmi_shootdown_cpus`, `run_crash_ipi_callback`.
- Shares global architecture state such as `machine_ops`, `crashing_cpu` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `pt_regs`, `machine_ops`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere reboot.h is included.
- Link/build signal: providers and callers of `native_machine_crash_shutdown`, `native_machine_shutdown`, `nmi_shootdown_cpus`, `run_crash_ipi_callback` must still agree on prototypes and calling convention.
- Runtime signal: boot, resume, kexec, or shutdown paths are the practical places where regressions surface.
