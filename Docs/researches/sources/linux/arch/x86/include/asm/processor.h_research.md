# Research: sources/linux/arch/x86/include/asm/processor.h

## Purpose
Provides a declaration-heavy architecture header for CPU and thread execution state. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`, `mm_struct`, `io_bitmap`, `vm86`, `cpuinfo_topology`, `cpuinfo_x86`, `x86_hw_tss`, `entry_stack`, ...
- Enums: `idle_boot_override`, `l1tf_mitigations`, `mds_mitigations`
- Functions/helpers surfaced here: `cpu_detect`, `init_cpu_devs`, `get_cpu_vendor`, `early_cpu_init`, `identify_secondary_cpu`, `print_cpu_info`, `print_cpu_msr`, `entry_SYSCALL32_ignore`, `current_save_fsgs`, `x86_task_fpu`, `fpu_thread_struct_whitelist`, `__get_wchan`, ...
- Notable macros/constants: `_ASM_X86_PROCESSOR_H`, `NET_IP_ALIGN`, `HBP_NUM`, `ARCH_MIN_TASKALIGN`, `ARCH_MIN_MMSTRUCT_ALIGN`, `X86_VENDOR_INTEL`, `X86_VENDOR_CYRIX`, `X86_VENDOR_AMD`, `X86_VENDOR_UMC`, `X86_VENDOR_CENTAUR`, `X86_VENDOR_TRANSMETA`, `X86_VENDOR_NSC`, ...
- External variables/state: `tlb_lli_4k`, `tlb_lli_2m`, `tlb_lli_4m`, `tlb_lld_4k`, `tlb_lld_2m`, `tlb_lld_4m`, `tlb_lld_1g`, `boot_cpu_data`, `new_cpu_data`, `cpu_caps_cleared`, ...

## Control Flow
The header exposes entry points such as `cpu_detect`, `init_cpu_devs`, `get_cpu_vendor`, `early_cpu_init`, `identify_secondary_cpu` that other x86 code calls as part of its runtime path. Inline helpers like `l1tf_pfn_limit`, `read_cr3_pa`, `native_read_cr3_pa`, `load_cr3`, `cpu_kernelmode_gs_base` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_PROCESSOR_H`, `NET_IP_ALIGN`, `HBP_NUM`, `ARCH_MIN_TASKALIGN` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `asm/processor-flags.h`, `asm/math_emu.h`, `asm/segment.h`, `asm/types.h`, `uapi/asm/sigcontext.h`, `asm/current.h`, `asm/cpufeatures.h`, `asm/cpuid/api.h`, `asm/page.h`, `asm/pgtable_types.h`, ...
- Data/type definitions referenced directly: `task_struct`, `mm_struct`, `io_bitmap`, `vm86`, `cpuinfo_topology`, `cpuinfo_x86`, `x86_hw_tss`, `entry_stack`, ...
- External state surfaced here: `tlb_lli_4k`, `tlb_lli_2m`, `tlb_lli_4m`, `tlb_lld_4k`, `tlb_lld_2m`, `tlb_lld_4m`, `tlb_lld_1g`, `boot_cpu_data`, ...
- Additional ABI markers: `idle_boot_override`, `l1tf_mitigations`, `mds_mitigations`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Acts as the call boundary for implementation units that provide `cpu_detect`, `init_cpu_devs`, `get_cpu_vendor`, `early_cpu_init`.
- Shares global architecture state such as `tlb_lli_4k`, `tlb_lli_2m`, `tlb_lli_4m`, `tlb_lld_4k` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`, `mm_struct`, `io_bitmap`, `vm86`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere processor.h is included.
- Link/build signal: providers and callers of `cpu_detect`, `init_cpu_devs`, `get_cpu_vendor`, `early_cpu_init` must still agree on prototypes and calling convention.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
