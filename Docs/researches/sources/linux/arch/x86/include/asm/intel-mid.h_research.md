# Research: sources/linux/arch/x86/include/asm/intel-mid.h

## Purpose
Declares the small Intel MID platform PCI and power-management hooks plus constants for the platform power/LSS register encoding.

## Important APIs/Data Structures
- Exported or inline routines: `intel_mid_pci_init`, `intel_mid_pci_set_power_state`, `intel_mid_pci_get_power_state`, `intel_mid_pwr_power_off`, `intel_mid_pwr_get_lss_id`
- Important macros/constants: `_ASM_X86_INTEL_MID_H`, `INTEL_MID_PWR_LSS_OFFSET`, `INTEL_MID_PWR_LSS_TYPE`

## Control Flow
Platform code calls the exported helpers to initialize MID PCI support, query or set power state, power off through the MID controller, or derive LSS IDs.

## Dependencies
- Direct includes: `<linux/pci.h>`.
- Build signal from the file itself: approximately 23 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by Intel MID platform support to coordinate PCI power state with the MID power controller.

## Risks
Platform-specific and narrow, but wrong power-state handoff can break device resume or shutdown on affected systems.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
