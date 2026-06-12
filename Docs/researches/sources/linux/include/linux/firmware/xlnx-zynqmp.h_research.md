# Research: sources/linux/include/linux/firmware/xlnx-zynqmp.h

## Purpose
This header is the umbrella AMD/Xilinx ZynqMP, Versal, and Versal NET platform-management firmware contract. It defines PM/TZ versioning, SMC identifiers, API ids, node/reset/config enums, query formats, and a large set of callable firmware operations.

## Important APIs/Data Structures
- Version and SMC constants include `ZYNQMP_PM_VERSION`, `ZYNQMP_TZ_VERSION`, `PM_SIP_SVC`, `GET_SIP_SVC_VERSION`, and payload/argument limits.
- Family and module ids distinguish ZynqMP, Versal, Versal NET, PM, XPM, XSEM, and TF-A command spaces.
- Enums model PM APIs, callback ids, return statuses, IOCTL ids, query ids, RPU modes, reset ids/actions, request ack modes, pinctrl parameters, shutdown types, SD/GEM configs, and feature config ids.
- `struct zynqmp_pm_query_data` carries query id plus three arguments.
- `zynqmp_pm_invoke_fn()` and `zynqmp_pm_invoke_fw_fn()` are generic invocation helpers.
- Reachable firmware exports functions for version/chip/family info, clocks, PLLs, SD/GEM tap/config, resets, boot mode, suspend, node power, eFUSE, FPGA load/status, GGS/PGGS, pinctrl, PDI load, notifiers, feature checks, secure register access, SGI registration, RPU/TCM mode, and node status.

## Control Flow
Drivers generally check API version or feature support, then call a typed wrapper for a PM operation. More generic users can form a raw PM API invocation. Power/resource flows request nodes, set requirements, and release nodes. FPGA flows load a bitstream/PDI and poll status. Pinctrl and clock flows request/configure resources through their dedicated wrappers.

## Dependencies
The header includes Linux types and error helpers plus the UFS and crypto sub-headers. Most typed APIs compile to `-ENODEV` stubs when `CONFIG_ZYNQMP_FIRMWARE` is not reachable.

## Integration Points
It is the common firmware boundary for clock, pinctrl, reset, FPGA, crypto, UFS, remoteproc, power-management, event-manager, and platform drivers.

## Risks
Many constants are firmware ABI values; changing or reusing them incorrectly breaks platform management. Callers must handle unsupported APIs, family differences, and `-ENODEV` stubs. Raw physical addresses and node ids need correct ownership and mapping.

## Test/Build Signals
Build with and without reachable firmware support. Runtime signals include successful PM version queries, feature-check results, expected return-status translation, clock/reset/pinctrl state changes, FPGA status reads, and correct error handling on unsupported firmware APIs.
