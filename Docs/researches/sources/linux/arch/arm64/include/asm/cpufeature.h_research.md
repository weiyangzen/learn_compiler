# Research: sources/linux/arch/arm64/include/asm/cpufeature.h

## Purpose
Serves as the central arm64 CPU feature contract: feature-register sanitization, capability descriptors, ELF HWCAP production, software overrides, and a large set of convenience predicates for runtime feature use.

## Important APIs/Data Structures
- Structs: `arm64_ftr_bits`, `arm64_ftr_override`, `arm64_ftr_reg`, `arm64_cpu_capabilities`, `midr_range`.
- Enums: `ftr_type`.
- Functions and entry points: `cpucap_default_scope`, `cpucap_match_all_early_cpus`, `cpucap_multi_entry_cap_matches`, `is_vhe_hyp_code`, `is_nvhe_hyp_code`, `is_hyp_code`, `boot_capabilities_finalized`, `system_capabilities_finalized`, ....
- Important macros/constants: `__ASM_CPUFEATURE_H`, `MAX_CPU_FEATURES`, `cpu_feature`, `ARM64_SW_FEATURE_OVERRIDE_NOKASLR`, `ARM64_SW_FEATURE_OVERRIDE_HVHE`, `ARM64_SW_FEATURE_OVERRIDE_RODATA_OFF`, `FTR_STRICT`, `FTR_NONSTRICT`, `FTR_SIGNED`, `FTR_UNSIGNED`, ....

## Control Flow
The control flow is mostly embodied in data structures and helper policy. Feature fields are classified by safe merge semantics, capability descriptors encode detection scope and conflict handling, boot and system passes finalize capability state, and inline predicates gate later code on the sanitized outcome.

## Dependencies
- Direct header dependencies: `<asm/alternative-macros.h>`, `<asm/cpucaps.h>`, `<asm/cputype.h>`, `<asm/hwcap.h>`, `<asm/sysreg.h>`, `<linux/bug.h>`, `<linux/jump_label.h>`, `<linux/kernel.h>`, ....
- Configuration gates visible in this file: `CONFIG_ARM64_AMU_EXTN`, `CONFIG_ARM64_BTI`, `CONFIG_ARM64_BTI_KERNEL`, `CONFIG_ARM64_DEBUG_PRIORITY_MASKING`, `CONFIG_ARM64_HW_AFDBM`, `CONFIG_ARM64_LPA2`, `CONFIG_ARM64_PA_BITS`, `CONFIG_ARM64_PTR_AUTH`, ....
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
This header is foundational for alternatives, errata workarounds, SVE/SME/MTE enablement, MMU policy, virtualisation feature exposure, HWCAP reporting, and late-CPU validation.

## Risks
This is one of the highest-leverage headers in arm64. Incorrect field policy or capability scoping can produce boot-time panics, unsafe heterogeneous-CPU behavior, or userspace-visible feature lies.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_AMU_EXTN`, `CONFIG_ARM64_BTI`, `CONFIG_ARM64_BTI_KERNEL`, `CONFIG_ARM64_DEBUG_PRIORITY_MASKING`, `CONFIG_ARM64_HW_AFDBM`, `CONFIG_ARM64_LPA2`, ..., so meaningful coverage depends on building the relevant arm64 configurations. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
