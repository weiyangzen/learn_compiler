# Research: sources/linux/include/linux/bus/stm32_firewall_device.h

## Purpose
Declares the consumer-side STM32 firewall APIs used by device drivers to parse firewall references and request access to protected resources.

## Important APIs/Data Structures
`struct stm32_firewall` stores an opaque controller pointer, up to five extra arguments, an entry name, argument count, and firewall ID. APIs parse firewall phandles, grant/release access, grant/release by subsystem ID, and allocate/grant all accesses for a device.

## Control Flow
When enabled, a driver obtains firewall references from a device node, requests access before touching hardware, and releases it after use. When disabled, inline stubs return `-ENODEV` or no-op.

## Dependencies
Includes device-tree, platform-device, and type headers; forward declares `struct stm32_firewall_controller`.

## Integration Points
Used by STM32 platform drivers and subsystems whose resources are mediated by access-controller device-tree properties.

## Risks
By-ID access bypasses assurance that the ID came from the device node, so misuse can request the wrong firewall entry. Callers must handle `U32_MAX` invalid IDs and disabled-framework stubs.

## Test/Build Signals
Config `CONFIG_STM32_FIREWALL` selects real helpers. Runtime tests should cover phandle parsing, multi-firewall devices, access denial, by-ID access, all-access allocation, and release paths.
