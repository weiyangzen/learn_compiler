# Research: sources/linux/drivers/char/ipmi/Kconfig

## Purpose
Defines the configuration surface for the IPMI subsystem under `drivers/char/ipmi`. It controls which transport drivers, userspace interfaces, BMC-side drivers, and tests are built, and it encodes several dependency relationships between the listed source modules.

## Important APIs/Data Structures
- `menuconfig IPMI_HANDLER`: top-level switch for the OpenIPMI message handler stack.
- Feature symbols tied to listed sources:
  - `IPMI_DEVICE_INTERFACE` -> `ipmi_devintf.c`
  - `IPMI_IPMB` -> `ipmi_ipmb.c`
  - `IPMB_DEVICE_INTERFACE` -> `ipmb_dev_int.c`
  - `ASPEED_BT_IPMI_BMC` -> `bt-bmc.c`
- Internal selects:
  - `IPMI_HANDLER` selects `IPMI_DMI_DECODE` when `DMI`.
  - BMC-side KCS and BT options select supporting infrastructure like `IPMI_KCS_BMC` and `REGMAP_MMIO`.

## Control Flow
Kconfig does not execute runtime logic, but it gates which control paths exist in the final kernel:
- `if IPMI_HANDLER` encloses host-side IPMI message handling features.
- BMC-side KCS/BT/SSIF/IPMB options remain available outside that block because they can exist independently.
- Test symbol `SSIF_IPMI_BMC_KUNIT_TEST` adds KUnit coverage for SSIF BMC state-machine behavior.

## Dependencies
- Hardware and bus dependencies are captured here: `HAS_IOMEM`, `I2C`, `I2C_SLAVE`, `PPC_POWERNV`, `SERIO`, `MFD_SYSCON`, architecture guards.

## Integration Points
- Directly feeds the `Makefile` object selection.
- Documents the conceptual split between host-side message handling and BMC-side emulation/device interfaces.

## Risks
- Some options are invisible helper bools (`IPMI_DMI_DECODE`, `IPMI_PLAT_DATA`), so dependency reasoning has to follow selects carefully.
- BMC-side options outside `if IPMI_HANDLER` can surprise readers expecting all IPMI items to hang off the main handler symbol.
- Help text contains minor spelling issues but no semantic ambiguity.

## Test/Build Signals
- Build presence of the listed `.c` files is controlled here.
- The KUnit symbol for SSIF BMC is the explicit test hook mentioned in this file.
