# Research: sources/linux/arch/x86/platform/intel-mid/pwr.c

## Purpose
This file implements the Intel MID PWRMU PCI driver that controls power state and wake behavior for south-complex devices on supported Intel MID SoCs.

## Important APIs/Data Structures
- `struct mid_pwr` stores the mapped register block, IRQ, availability state, lock, and cached Logical SubSystem state per device.
- `intel_mid_pci_set_power_state()` and `intel_mid_pci_get_power_state()` are exported platform PM hooks used by PCI code.
- `intel_mid_pwr_power_off()` sends the S5 trigger command through the PWRMU block.
- `intel_mid_pwr_get_lss_id()` decodes the device-specific LSS ID from a vendor PCI capability.
- Probe-time helpers `mid_set_initial_state()`, `pnw_set_initial_state()`, and `tng_set_initial_state()` initialize device power-state registers.

## Control Flow
- The builtin PCI driver probes supported Penwell and Tangier PWRMU devices, maps BAR0, disables interrupts, initializes hardware state, requests the IRQ, and marks the singleton `midpwr` as available.
- PCI power-state requests clamp requested states to `D0..D3hot`, map the target device to an LSS slot, then serialize register updates with a mutex.
- Shared LSS lines use `__find_weakest_power_state()` so one device cannot force a deeper low-power state than another sharer allows.
- Shutdown sends a trigger-style `CMD_SET_CFG` command that targets system state S5.

## Dependencies
- Relies on MID platform definitions from `<asm/intel-mid.h>`.
- Integrates with the PCI core, MMIO register accessors, and IRQ subsystem.
- The code expects `drivers/pci/pci-mid.c` to use matching LSS semantics, as noted in comments.

## Integration Points
- Supplies the backend used by Intel MID PCI platform PM operations.
- Provides the platform poweroff primitive used by `intel-mid.c`.

## Risks
- Incorrect LSS mapping or shared-state arbitration can power off the wrong south-complex function.
- `intel_mid_pci_set_power_state()` logs failures but still returns `0`, so callers do not see transport errors directly.
- Hardware busy-wait loops and command-completion assumptions are platform-sensitive.

## Test/Build Signals
- Built with `CONFIG_X86_INTEL_MID` and registered as a builtin PCI driver.
- Probe success, warning logs on unexpected IRQs, and visible PCI device power behavior are the main runtime signals.
