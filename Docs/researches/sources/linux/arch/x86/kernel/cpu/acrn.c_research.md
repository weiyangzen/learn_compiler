# Research: sources/linux/arch/x86/kernel/cpu/acrn.c

## Purpose
This file provides x86 guest detection and basic platform integration for the ACRN hypervisor. It detects ACRN via CPUID, installs the hypervisor callback vector, exposes callback handler registration, and supplies TSC calibration and x2APIC capability hooks to the generic hypervisor framework.

## Important APIs/Data Structures
- `acrn_detect()`: returns the ACRN CPUID base if present.
- `acrn_init_platform()`: installs `HYPERVISOR_CALLBACK_VECTOR` and overrides `x86_platform.calibrate_tsc/cpu`.
- `acrn_x2apic_available()`: reports x2APIC availability based on boot CPU features.
- `DEFINE_IDTENTRY_SYSVEC(sysvec_acrn_hv_callback)`: interrupt handler for ACRN hypervisor callbacks.
- `acrn_setup_intr_handler()` and `acrn_remove_intr_handler()`: exported registration API for a single callback consumer.
- `const struct hypervisor_x86 x86_hyper_acrn`: descriptor used by x86 hypervisor detection.

## Control Flow
During hypervisor detection, `acrn_detect()` probes for the ACRN CPUID base. If matched, the generic hypervisor framework uses `x86_hyper_acrn` and calls `acrn_init_platform()`, which installs the system vector handler and switches time calibration to `acrn_get_tsc_khz`. At runtime, hypervisor callbacks arrive on `sysvec_acrn_hv_callback`, which acknowledges APIC EOI, updates IRQ stats, and invokes the currently registered `acrn_intr_handler` if present.

## Dependencies
- x86 hypervisor framework, APIC/IDT helpers, IRQ register tracking, and ACRN-specific CPUID/TSC helpers from `<asm/acrn.h>`.

## Integration Points
- Registers into the x86 hypervisor selection table via `x86_hyper_acrn`.
- Exports interrupt handler setup/removal functions for other in-kernel ACRN guest components.
- Hooks the generic `x86_platform` calibration callbacks.

## Risks
- Only a single callback handler pointer is supported; competing users would overwrite each other.
- Missing EOI handling would block lower-priority interrupts, so the explicit `apic_eoi()` ordering is essential.

## Test/Build Signals
- Build signal is successful compilation when `CONFIG_ACRN_GUEST` is enabled.
- Runtime signals are correct ACRN detection, functioning callback interrupts, and correct TSC calibration inside an ACRN guest.
