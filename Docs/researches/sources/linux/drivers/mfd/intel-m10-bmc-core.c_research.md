# Research: sources/linux/drivers/mfd/intel-m10-bmc-core.c

## Purpose
This file contains common Intel MAX 10 BMC logic shared by SPI and PMCI transports. It provides safe system-register access, exported sysfs attributes, firmware-update state tracking, and common subdevice registration.

## Important APIs/Data Structures
The core operates on `struct intel_m10bmc` and `struct intel_m10bmc_platform_info` from the public M10 BMC header. `m10bmc_fw_state_set()` updates `bmcfw_state` under `bmcfw_lock`. `m10bmc_sys_read()` and `m10bmc_sys_update_bits()` add the CSR base offset and protect handshake register ranges during secure update phases.

## Control Flow
Transport drivers allocate and initialize `intel_m10bmc`, set the regmap and device, then call `m10bmc_dev_init()`. That stores platform info, sets drvdata, initializes the firmware lock, and registers platform-specific child cells. Sysfs show methods read build version, firmware version, MAC address, and MAC count through `m10bmc_sys_read()`.

## Dependencies
It depends on regmap range helpers, MFD core, exported M10 BMC register definitions, sysfs attributes, and rwsem locking.

## Integration Points
SPI and PMCI drivers import the `INTEL_M10_BMC_CORE` namespace. Child drivers use exported helpers for CSR and secure-update coordination, while userspace sees `bmc_version`, `bmcfw_version`, `mac_address`, and `mac_count`.

## Risks
Handshake registers can return `-EBUSY` during secure-update prepare/write states; child drivers must handle that. Incorrect CSR maps or handshake ranges would route reads to the wrong offsets or block safe accesses.

## Test/Build Signals
Build signals are exported symbols and namespace imports from transport modules. Runtime signals include sysfs attributes reading sensible values and subdevice registration succeeding.
