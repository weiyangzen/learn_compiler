# Research: sources/linux/drivers/pwm/pwm-dwc.c

## Purpose
`pwm-dwc.c` is the PCI binding for the Synopsys DesignWare PWM controller. It maps PCI BAR space, instantiates one or more DesignWare PWM chips, and handles PCI/runtime/system PM.

## Important APIs/Data Structures
- `struct dwc_pwm_info` describes the number of PWM blocks and MMIO size per block.
- `struct dwc_pwm_drvdata` stores common BAR base, info, and an array of registered PWM chips.
- `dwc_pwm_init_one()` allocates a shared-core chip, assigns its per-block base, and registers it.
- PM callbacks save and restore DesignWare load/control registers.

## Control Flow
PCI probe enables the device, sets bus master, allocates driver data sized for the number of blocks, maps BAR 0, initializes each PWM block through `dwc_pwm_alloc()`, stores driver data, and enables runtime PM. Remove forbids runtime PM and resumes the device. Suspend rejects system suspend if any PWM is enabled, otherwise saves all timer registers. Resume restores saved load counts and control registers.

## Dependencies
The driver depends on PCI managed resource APIs, runtime PM, the shared DesignWare core from `pwm-dwc-core.c`, and definitions from `pwm-dwc.h`.

## Integration Points
It matches Intel PCI device `0x4bb7` with Elkhart Lake info, imports namespace `dwc_pwm`, and exposes each DesignWare block as a separate PWM chip under the same PCI device.

## Risks
System suspend fails with `-EBUSY` if consumers leave PWMs enabled. The typo-like `DEFAULT_MOUDLE_NAMESPACE` macro appears in the source, while namespace import is handled in the header. Register save/restore assumes the device is accessible during PM callbacks. The current table only describes the Elkhart Lake layout.

## Test/Build Signals
Build requires `CONFIG_PWM_DWC` with PCI and `PWM_DWC_CORE`. Runtime checks should cover PCI probe, BAR mapping, multiple chip registration, suspend rejection with active PWM, register restore after resume, and runtime PM behavior on remove.
