# Research: sources/linux/drivers/infiniband/ulp/Makefile

## Purpose
This Makefile selects which InfiniBand upper-layer protocol subdirectories are built based on kernel configuration symbols. It is the aggregation point for ULP modules beneath `drivers/infiniband/ulp`.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_IPOIB) += ipoib/` includes the IP-over-InfiniBand driver subtree.
- `obj-$(CONFIG_INFINIBAND_SRP) += srp/` includes SRP initiator support.
- `obj-$(CONFIG_INFINIBAND_SRPT) += srpt/` includes SRP target support.
- `obj-$(CONFIG_INFINIBAND_ISER) += iser/` includes iSER initiator support.
- `obj-$(CONFIG_INFINIBAND_ISERT) += isert/` includes iSER target support.
- `obj-$(CONFIG_INFINIBAND_RTRS) += rtrs/` includes RTRS support.

## Control Flow
Kbuild evaluates each `obj-$()` assignment during kernel build. Enabled tristate/bool symbols add the corresponding subdirectory to the build traversal. Disabled symbols omit the subtree completely. Module versus built-in behavior is determined by the selected Kconfig value and downstream Makefiles.

## Dependencies
This file depends on Kbuild variable expansion and Kconfig symbols defined in the InfiniBand ULP subtrees and broader RDMA configuration. It does not include source-level dependencies itself.

## Integration Points
The top-level InfiniBand driver Makefile reaches this file when ULP support is part of the build. The `ipoib/Makefile` in this work item is reached only when `CONFIG_INFINIBAND_IPOIB` enables `ipoib/`.

## Risks
Incorrect symbol names silently omit a protocol subtree or build it under the wrong condition. Adding a new ULP requires matching Kconfig entries and a subdirectory Makefile. Ordering can matter if later directories rely on generated headers or shared objects, though this file only lists independent subdirectories.

## Test/Build Signals
Build signals include `make drivers/infiniband/ulp/` selecting only configured subdirectories, successful module/built-in generation for enabled ULPs, and no descent into disabled protocol directories. Configuration tests should toggle each listed symbol and inspect built object lists.
