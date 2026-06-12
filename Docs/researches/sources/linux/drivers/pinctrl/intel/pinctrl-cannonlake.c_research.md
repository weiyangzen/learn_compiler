# Research: sources/linux/drivers/pinctrl/intel/pinctrl-cannonlake.c

## Purpose
This file describes Intel Cannon Lake-H and Cannon Lake-LP PCH pinctrl/GPIO layouts for the shared Intel pinctrl core. It provides pin descriptors, optional groups/functions for muxable buses, community layouts, ACPI IDs, and platform-driver registration.

## Important APIs/Data Structures
Register macros define H and LP community offsets for ownership, pad config locks, host software ownership, and GPI status/enable registers. `CNL_H_COMMUNITY()` and `CNL_LP_COMMUNITY()` wrap `INTEL_COMMUNITY_GPPS()`. `cnlh_soc_data` and `cnllp_soc_data` contain pin tables, group/function tables where present, community descriptors, and counts.

## Control Flow
`module_platform_driver(cnl_pinctrl_driver)` registers a platform driver using `intel_pinctrl_probe_by_hid`. ACPI HID `INT3450` selects Cannon Lake-H data; `INT34BB` selects Cannon Lake-LP data. All pinctrl, GPIO, IRQ, and PM behavior is performed by the shared Intel core after matching.

## Dependencies
The file depends on `pinctrl-intel.h`, kernel platform/module/PM support, ACPI device matching, and the shared Intel pinctrl namespace.

## Integration Points
ACPI HID data carries a pointer to the right `intel_pinctrl_soc_data`. Shared core integration includes community register offsets, GPP-to-GPIO base mappings, and mux group/function definitions for SPI, I2C, UART, CNV/vGPIO, JTAG, HVCMOS, and other pad groups.

## Risks
H and LP variants have different pin counts, community splits, and register offsets. Confusing the ACPI mapping or community macros can lead to invalid MMIO access or wrong GPIO numbering. Some groups use per-pin mux mode arrays, so edits must preserve pin/mode array alignment.

## Test/Build Signals
Build signal is `CONFIG_PINCTRL_CANNONLAKE` compiling and importing `PINCTRL_INTEL`. Runtime signals are correct ACPI binding, successful `intel_pinctrl_probe_by_hid`, expected pin names in debugfs, and working GPIO/IRQ behavior through the shared core.
