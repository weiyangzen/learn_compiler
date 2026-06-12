# Research: sources/linux/include/uapi/linux/psci.h

## Purpose
Defines ARM PSCI function IDs, power-state field masks, version helpers, feature flags, and return codes for firmware calls.

## Important APIs/Data Structures
Important constants include PSCI 0.2/1.0/1.1/1.3 32-bit and 64-bit function IDs, power-state ID/type/affinity masks, reset/off types, `PSCI_VERSION_*` helpers, feature flags, suspend modes, and `PSCI_RET_*` status codes.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_PSCI_H`, `PSCI_0_2_FN_BASE`, `PSCI_0_2_FN`, `PSCI_0_2_64BIT`, `PSCI_0_2_FN64_BASE`, `PSCI_0_2_FN64`, `PSCI_0_2_FN_PSCI_VERSION`, `PSCI_0_2_FN_CPU_SUSPEND`, `PSCI_0_2_FN_CPU_OFF`, `PSCI_0_2_FN_CPU_ON`, `PSCI_0_2_FN_AFFINITY_INFO`, `PSCI_0_2_FN_MIGRATE`, `PSCI_0_2_FN_MIGRATE_INFO_TYPE`, `PSCI_0_2_FN_MIGRATE_INFO_UP_CPU`, `PSCI_0_2_FN_SYSTEM_OFF`, `PSCI_0_2_FN_SYSTEM_RESET`.

## Control Flow
Kernel or low-level users construct PSCI function IDs and arguments, invoke firmware via SMC/HVC, and interpret standardized return codes and feature bits.

## Dependencies
Includes `linux/const.h` for `BIT` and constant helpers. Include guard: `_UAPI_LINUX_PSCI_H`.

## Integration Points
Used by ARM/arm64 boot, CPU hotplug, suspend, reset, firmware drivers, and platform validation tools.

## Risks
Values mirror firmware specification identifiers; any renumbering breaks firmware calls. Bit-field masks must match PSCI versions, especially extended power-state encodings and vendor reset ranges.

## Test/Build Signals
Signals include ARM/arm64 build coverage, PSCI firmware feature probing tests, CPU hotplug/suspend smoke tests, and compile tests for constant expression use.
