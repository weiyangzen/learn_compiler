# Research: sources/linux/arch/x86/include/asm/microcode.h

## Purpose
Defines the x86 microcode-loading contract, including generic CPU signature structures, generic load hooks, Intel microcode header layouts, and NMI-safe late-loading controls.

## Important APIs/Data Structures
- `struct cpu_signature` and `struct ucode_cpu_info` hold the CPU signature/platform/revision tuple and the loaded blob pointer.
- `load_ucode_bsp()`, `load_ucode_ap()`, `microcode_bsp_resume()`, and `microcode_loader_disabled()` are the generic load lifecycle hooks.
- `struct microcode_header_intel`, `struct microcode_intel`, `intel_microcode_get_datasize()`, `intel_get_platform_id()`, and `intel_get_microcode_revision()` cover the Intel-specific public format and query path.
- `microcode_nmi_handler()`, `microcode_offline_nmi_handler()`, and `microcode_nmi_handler_enabled()` expose the late-loading/NMI interaction.

## Control Flow
- The generic load hooks vanish into stubs when `CONFIG_MICROCODE` is disabled, keeping callers buildable while dropping functionality.
- Intel revision probing is explicit: zero `MSR_IA32_UCODE_REV`, execute CPUID leaf 1 as required by the SDM, then read back the revision from the same MSR.
- Late-loading support uses a static key so the NMI handler path has near-zero overhead when that feature is disabled.

## Dependencies
- Depends on `asm/msr.h` because microcode revision and platform ID queries are MSR- and CPUID-driven.

## Integration Points
- Used by early initrd-based microcode loading, AP bring-up, suspend/resume recovery, Intel IFS-related consumers, and late-loading infrastructure.
- The public Intel microcode header definitions are intentionally exported for other in-kernel feature consumers.

## Risks
- Microcode loading is both vendor-specific and timing-sensitive. Incorrect revision reads or header parsing can misapply updates or misreport status.
- NMI-assisted late loading adds another layer of concurrency and therefore benefits from the static-key gating exposed here.

## Test/Build Signals
- The key build signals are `CONFIG_MICROCODE`, `CONFIG_CPU_SUP_INTEL`, and `CONFIG_MICROCODE_LATE_LOADING`.
- The `initrd_start_early` dependency and the Intel revision helper are strong indicators that this file is validated during early boot and microcode update tests.
