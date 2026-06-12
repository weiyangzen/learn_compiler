# Research: sources/linux/arch/x86/include/asm/resctrl.h

## Purpose
Provides a declaration-heavy architecture header for resource-control state. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `resctrl_pqr_state`, `rdt_resource`
- Enums: `resctrl_event_id`
- Functions/helpers surfaced here: `resctrl_cpu_detect`, `resctrl_arch_alloc_capable`, `resctrl_arch_enable_alloc`, `resctrl_arch_disable_alloc`, `resctrl_arch_mon_capable`, `resctrl_arch_enable_mon`, `resctrl_arch_disable_mon`, `__resctrl_sched_in`, `resctrl_arch_round_mon_val`, `resctrl_arch_set_cpu_default_closid_rmid`, `resctrl_arch_set_closid_rmid`, `resctrl_arch_match_closid`, ...
- Notable macros/constants: `_ASM_X86_RESCTRL_H`, `X86_RESCTRL_EMPTY_CLOSID`
- External variables/state: `rdt_alloc_capable`, `rdt_mon_capable`

## Control Flow
The header exposes entry points such as `resctrl_cpu_detect` that other x86 code calls as part of its runtime path. Inline helpers like `resctrl_arch_alloc_capable`, `resctrl_arch_enable_alloc`, `resctrl_arch_disable_alloc`, `resctrl_arch_mon_capable`, `resctrl_arch_enable_mon` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_RESCTRL_H`, `X86_RESCTRL_EMPTY_CLOSID` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/jump_label.h`, `linux/percpu.h`, `linux/resctrl_types.h`, `linux/sched.h`, `asm/msr.h`
- Data/type definitions referenced directly: `resctrl_pqr_state`, `rdt_resource`
- External state surfaced here: `rdt_alloc_capable`, `rdt_mon_capable`
- Additional ABI markers: `resctrl_event_id`

## Integration Points
- Acts as the call boundary for implementation units that provide `resctrl_cpu_detect`.
- Shares global architecture state such as `rdt_alloc_capable`, `rdt_mon_capable` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `resctrl_pqr_state`, `rdt_resource`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere resctrl.h is included.
- Link/build signal: providers and callers of `resctrl_cpu_detect` must still agree on prototypes and calling convention.
