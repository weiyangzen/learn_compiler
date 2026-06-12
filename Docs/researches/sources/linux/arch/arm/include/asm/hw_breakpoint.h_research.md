# Research: sources/linux/arch/arm/include/asm/hw_breakpoint.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for hw_breakpoint.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `encode_ctrl_reg`, `arch_bp_generic_fields`, `arch_check_bp_in_kernelspace`, `hw_breakpoint_arch_parse`, `hw_breakpoint_exceptions_notify`, `arch_get_debug_arch`, `arch_get_max_wp_len`, `clear_ptrace_hw_breakpoint`, and 4 more.
- Important data structures include structs `task_struct`, `arch_hw_breakpoint_ctrl`, `arch_hw_breakpoint`, `perf_event_attr`, `notifier_block`, `perf_event`, and 1 more.
- Notable macros or constants include `_ARM_HW_BREAKPOINT_H`, `ARM_DEBUG_ARCH_RESERVED`, `ARM_DEBUG_ARCH_V6`, `ARM_DEBUG_ARCH_V6_1`, `ARM_DEBUG_ARCH_V7_ECP14`, `ARM_DEBUG_ARCH_V7_MM`, `ARM_DEBUG_ARCH_V7_1`, `ARM_DEBUG_ARCH_V8`, and 34 more.
- Extern symbols referenced or declared here include `arch_bp_generic_fields`, `arch_check_bp_in_kernelspace`, `hw_breakpoint_arch_parse`, `hw_breakpoint_exceptions_notify`, `arch_get_debug_arch`, `arch_get_max_wp_len`, and 1 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_HAVE_HW_BREAKPOINT`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is concentrated in inline helpers such as `encode_ctrl_reg`, `arch_bp_generic_fields`, `arch_check_bp_in_kernelspace`, `hw_breakpoint_arch_parse`, and 8 more; these paths emit low-level instructions like `mrc`, `mcr` directly at the call site.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `task_struct`, `arch_hw_breakpoint_ctrl`, `arch_hw_breakpoint`, `perf_event_attr`, `notifier_block`, `perf_event`, and 1 more; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_HAVE_HW_BREAKPOINT`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `arch_bp_generic_fields`, `arch_check_bp_in_kernelspace`, `hw_breakpoint_arch_parse`, `hw_breakpoint_exceptions_notify`, `arch_get_debug_arch`, `arch_get_max_wp_len`, `clear_ptrace_hw_breakpoint`, `encode_ctrl_reg`, and 4 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Inline assembly is a primary risk area because it assumes specific ARM instruction availability, register conventions, and toolchain behavior.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `_ARM_HW_BREAKPOINT_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
