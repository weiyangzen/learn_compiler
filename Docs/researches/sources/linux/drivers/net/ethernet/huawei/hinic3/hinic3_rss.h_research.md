# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_rss.h

## Purpose
This header exposes the HINIC3 RSS lifecycle to the rest of the NIC driver. It keeps RSS implementation details in `hinic3_rss.c` while allowing netdev setup, open, close, and teardown code to initialize, enable, disable, and clear RSS resources.

## Important APIs and Data Structures
The header declares `hinic3_rss_init`, `hinic3_rss_uninit`, `hinic3_try_to_enable_rss`, and `hinic3_clear_rss_config`. It includes `linux/netdevice.h` because all functions operate on `struct net_device *`.

## Control Flow
Consumers are expected to call `hinic3_try_to_enable_rss` during feature and queue-count setup, `hinic3_rss_init` when hardware traffic resources are being enabled, `hinic3_rss_uninit` during shutdown, and `hinic3_clear_rss_config` during final resource cleanup.

## Dependencies
The header has only a netdevice dependency. It intentionally hides HINIC3 management command formats, RSS key sizes, and RSS type structures from callers.

## Integration Points
This header is included by HINIC3 netdev management code that coordinates feature negotiation, queue-pair allocation, and device open/close. Its API bridges the RSS implementation to queue sizing decisions and hardware enable state.

## Risks
The prototypes do not encode ordering requirements. Calling `hinic3_rss_init` before `hinic3_try_to_enable_rss` has allocated key/indirection arrays would lead to invalid state in the implementation. Callers must also avoid double-clear or clear-while-enabled ordering bugs.

## Test/Build Signals
Compile-time signals are clean linkage from netdev code to `hinic3_rss.c`. Runtime signals are successful RSS enable/disable sequencing and no NULL pointer dereferences in feature-disabled or single-queue configurations.
