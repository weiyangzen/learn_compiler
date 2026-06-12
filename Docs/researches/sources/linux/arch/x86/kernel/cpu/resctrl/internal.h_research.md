# Research: sources/linux/arch/x86/kernel/cpu/resctrl/internal.h

## Purpose
This header defines x86-private resctrl structures, constants, helper casts, CPUID/MSR layout unions, and optional Intel AET hooks. It is the architectural contract shared across the x86 resctrl implementation files.

## Important APIs/data structures
- State types:
  - `struct arch_mbm_state`
  - `struct rdt_hw_ctrl_domain`
  - `struct rdt_hw_l3_mon_domain`
  - `struct rdt_perf_pkg_mon_domain`
  - `struct msr_param`
  - `struct rdt_hw_resource`
- Helper casts:
  - `resctrl_to_arch_ctrl_dom()`
  - `resctrl_to_arch_mon_dom()`
  - `resctrl_to_arch_res()`
- Hardware description unions for CPUID 0x10 and AMD ABMC configuration.
- Prototypes for the x86 resctrl support surface.

## Control flow
As a header, it provides no runtime flow. Its main effect is to standardize how implementation files locate architecture-private state from generic resctrl objects and how they interpret CPUID/MSR fields.

## Dependencies
- Generic `<linux/resctrl.h>`.
- x86 resource semantics such as MBA width offsets, ABMC/SDCIAE bits, and RMID error flag meanings.

## Integration points
- Included by all major x86 resctrl source files.
- Optional Intel AET support is abstracted behind inline stubs when `CONFIG_X86_CPU_RESCTRL_INTEL_AET` is disabled, letting callers compile unconditionally.

## Risks
- This file is highly coupled to both generic resctrl core types and hardware details; field drift has wide blast radius.
- Helper cast misuse can silently reinterpret generic pointers as the wrong resource/domain type.
- The header embeds feature assumptions, e.g. MBM state indexing and CPUID union layouts, that need synchronized maintenance with vendor specs.

## Test/build signals
- Compile-time breakage is likely if generic resctrl types change.
- Runtime issues would typically surface as wrong resource enumeration, bad MSR programming, or incorrect monitoring values.
