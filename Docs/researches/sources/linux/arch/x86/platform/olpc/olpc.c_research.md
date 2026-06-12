# Research: sources/linux/arch/x86/platform/olpc/olpc.c

## Purpose
This file is the shared OLPC x86 platform core. It detects OLPC firmware/platform identity, implements Embedded Controller command transport for XO-1/XO-1.5, and registers platform devices plus board capability flags.

## Important APIs/Data Structures
- Global `olpc_platform_info` stores board revision and feature flags.
- `olpc_xo1_ec_cmd()` is the low-level EC command transport over I/O ports with timeout and retry behavior.
- `platform_detect()` inspects the OF device tree root for OLPC markers and board revision.
- `ec_xo1_driver` and `ec_xo1_5_driver` define per-model EC behavior, including suspend/resume hooks for XO-1.
- `olpc_init()` is the main platform init entry point.

## Control Flow
- Boot parameter `olpc_ec_timeout=` can override default EC polling delays.
- EC command execution clears stale output, waits for the controller to quiesce, transmits command and payload, and may restart on output-buffer timeout quirks.
- `olpc_init()` exits unless OFW is present and the root node identifies an OLPC architecture.
- It registers the correct EC driver for XO-1 or XO-1.5, registers an `olpc-ec` platform device, sets DCON capability flags, optionally changes PCI arch init for XO-1 without VSA2, and adds XO-1-specific platform devices.

## Dependencies
- Depends on OFW presence and device-tree properties, Geode helpers, OLPC OFW helpers, and the generic OLPC EC framework.
- Optional PCI integration depends on `CONFIG_PCI_OLPC`.

## Integration Points
- Supplies the shared EC backend used by XO-1/XO-1.5 SCI and power-management code.
- Publishes `olpc_platform_info` as an exported symbol for other OLPC drivers.
- Installs platform devices that trigger other OLPC drivers in this directory and elsewhere.

## Risks
- EC transport is timing-sensitive and contains restart logic for hardware quirks; regressions here would affect many OLPC subsystems.
- Board-revision thresholds decide major behavior splits such as XO-1 versus XO-1.5 handling.

## Test/Build Signals
- Built with `CONFIG_OLPC`.
- Runtime signals include board-revision logs, EC timeout warnings, and successful registration of OLPC platform devices.
