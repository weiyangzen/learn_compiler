# Research: sources/linux/drivers/platform/x86/intel/atomisp2/pm.c

## Purpose
This dummy PCI driver power-gates Intel AtomISP2 ISP devices on Bay Trail and Cherry Trail systems so the platform can save power and enter S0ix when no real AtomISP driver is used.

## Important APIs/Data Structures
The driver matches Intel PCI device IDs `0x0f38` and `0x22b8`. Register constants cover ISP PCI interrupt/CSI control and IOSF PMC `ISPSSPM0` fields. `isp_set_power()` writes IOSF mailbox bits and polls status.

## Control Flow
Probe allows runtime PM and immediately runtime-suspends the device. Suspend disables PCI interrupts, turns off CSI ports, saves PCI state, marks the device D3cold, and powers off the IUNIT via IOSF. Resume powers the IUNIT back on, marks D0, and restores PCI state. Remove resumes the device and forbids runtime PM.

## Dependencies
The module depends on PCI, runtime PM, sleep PM callbacks, IOSF MBI access, and Intel platform PMC registers. It is intended to be mutually exclusive with a functional AtomISP driver.

## Integration Points
It registers as a PCI driver named `intel_atomisp2_pm` and integrates only through power management, not V4L2 camera functionality. The parent Kconfig excludes it when `INTEL_ATOMISP` is enabled.

## Risks
Power control uses hardware-specific IOSF mailbox fields and assumes config-space access disappears after power gating. Timeout handling returns `-EBUSY` from `isp_set_power()`, but suspend ignores that return. Incorrect use alongside a real ISP driver could break camera operation.

## Test/Build Signals
Build requires `CONFIG_INTEL_ATOMISP2_PM`, PCI, IOSF_MBI, and PM. Runtime signals include PCI probe on supported IDs, successful runtime suspend, and absence of IUNIT power on/off timeout messages.
