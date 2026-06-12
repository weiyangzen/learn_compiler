# Research: sources/linux/include/linux/bus/stm32_firewall.h

## Purpose
Declares the controller-side STM32 firewall framework interface for registering firewall controllers and selectively populating protected devices.

## Important APIs/Data Structures
Firewall type flags include `STM32_PERIPHERAL_FIREWALL`, `STM32_MEMORY_FIREWALL`, and `STM32_NOTYPE_FIREWALL`. `struct stm32_firewall_controller` stores controller identity, MMIO base, list node, type, entry limit, and access-grant/release callbacks.

## Control Flow
Controllers register with `stm32_firewall_controller_register()`, expose callbacks to grant peripheral or memory-range access, optionally populate device-tree nodes with `stm32_firewall_populate_bus()`, then unregister.

## Dependencies
Includes kernel, list, device-tree, platform-device, and type headers.

## Integration Points
Integrates STM32 firewall hardware drivers with platform bus population and consumer access checks.

## Risks
Incorrect callback implementation can expose protected resources or prevent device probing. `max_entries` and ID validation are controller-specific and must match hardware.

## Test/Build Signals
Build validates the controller structure and callback signatures. Runtime signals include successful controller registration, protected-node population, denied inaccessible devices, and clean unregister.
