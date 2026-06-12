# Research: sources/linux/drivers/char/ipmi/Makefile

## Purpose
Maps IPMI Kconfig symbols to build targets and aggregates the system-interface subdriver objects for the host-side `ipmi_si` module.

## Important APIs/Data Structures
- Composite object definition:
  - `ipmi_si-y := ipmi_si_intf.o ipmi_kcs_sm.o ipmi_smic_sm.o ipmi_bt_sm.o ...`
- Conditional additions:
  - `ipmi_si-$(CONFIG_HAS_IOPORT) += ipmi_si_port_io.o`
  - `ipmi_si-$(CONFIG_PCI) += ipmi_si_pci.o`
  - `ipmi_si-$(CONFIG_IPMI_LS2K) += ipmi_si_ls2k.o`
- Direct object mappings for files in this work item:
  - `obj-$(CONFIG_IPMI_DEVICE_INTERFACE) += ipmi_devintf.o`
  - `obj-$(CONFIG_IPMI_DMI_DECODE) += ipmi_dmi.o`
  - `obj-$(CONFIG_IPMI_IPMB) += ipmi_ipmb.o`
  - `obj-$(CONFIG_ASPEED_BT_IPMI_BMC) += bt-bmc.o`
  - `obj-$(CONFIG_IPMB_DEVICE_INTERFACE) += ipmb_dev_int.o`

## Control Flow
The Makefile defines no runtime behavior. Its main control flow is build composition:
- `ipmi_bt_sm.o` and `ipmi_kcs_sm.o` are always compiled into `ipmi_si.o` when `CONFIG_IPMI_SI` is enabled.
- Standalone objects are compiled as separate modules or built-ins depending on their Kconfig symbols.

## Dependencies
- Consumes the symbol graph from `Kconfig`.
- Relies on the kernel kbuild pattern of `obj-*` and composite `foo-y`.

## Integration Points
- This file is the concrete link between the researched source files and the final kernel image/module set.
- It shows that `ipmi_bt_sm.c` and `ipmi_kcs_sm.c` are not standalone drivers; they are support objects inside `ipmi_si.o`.

## Risks
- Misreading this file can lead to wrong assumptions about module boundaries, especially for the `*_sm.c` state machines.
- Symbol mismatches between Kconfig and Makefile would silently drop modules, though no such mismatch is evident in the listed files.

## Test/Build Signals
- Successful builds of the listed objects are conditioned here.
- The absence or presence of resulting modules like `ipmi_si`, `ipmi_devintf`, `ipmi_ipmb`, `bt-bmc`, and `ipmb_dev_int` is directly explained by this file.
