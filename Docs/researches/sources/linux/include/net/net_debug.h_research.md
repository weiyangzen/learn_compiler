# Research: sources/linux/include/net/net_debug.h

## Purpose
This header centralizes network-device logging macros and debug assertions.

## Important APIs and Data Structures
It declares severity-specific `netdev_*()` printk helpers, once-only macros, `netdev_dbg()` and `netdev_vdbg()` variants controlled by dynamic debug or DEBUG, `netif_*()` macros gated by driver message-enable bits, conditional debug printing, and `DEBUG_NET_WARN_ON*` macros that become real warnings only under `CONFIG_DEBUG_NET`.

## Control Flow
Drivers call `netdev_*()` for device-scoped logs or `netif_*()` when a private `msg_enable` bitmap should gate output. Compile-time conditionals select dynamic-debug, DEBUG, or no-op behavior. Debug assertions either warn at runtime or become compile-time expression checks.

## Dependencies
It depends on printk levels, dynamic debug, netdevice declarations, WARN macros, and driver `msg_enable` conventions.

## Integration Points
This is a common logging integration point for almost every network driver and core networking component.

## Risks
Format-string correctness and side effects in disabled debug arguments matter. Message gating must not hide important errors, and debug-only assertions must not be relied on for production validation.

## Test and Build Signals
Build signals include configurations with dynamic debug, DEBUG, and `CONFIG_DEBUG_NET` enabled or disabled. Runtime signals include correctly prefixed netdev logs and expected once-only/debug-gated output.
