# Research: sources/linux/drivers/infiniband/Makefile

## Purpose
This Makefile includes the RDMA/InfiniBand core, hardware, upper-layer protocol, and software-provider subdirectories when `CONFIG_INFINIBAND` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND) += core/`
- `obj-$(CONFIG_INFINIBAND) += hw/`
- `obj-$(CONFIG_INFINIBAND) += ulp/`
- `obj-$(CONFIG_INFINIBAND) += sw/`

## Control Flow
There is no runtime control flow. Kbuild descends into all four subsystem subdirectories only when the top-level InfiniBand symbol is enabled.

## Dependencies
This file depends solely on `CONFIG_INFINIBAND`; finer dependency selection occurs in the nested Makefiles and Kconfig files.

## Integration Points
It is the top-level build bridge from RDMA Kconfig to core implementation, hardware providers, software providers, and ULP modules. Even if no hardware driver is selected, `core/` is included for common RDMA objects.

## Risks
Because all subdirectories are gated together, nested Makefiles must avoid building unselected objects. Any future subdirectory needs matching Kconfig inclusion and object gating.

## Test/Build Signals
Build with `CONFIG_INFINIBAND=n` to ensure no subdirectories are entered, and with `CONFIG_INFINIBAND=m/y` to ensure core plus selected providers and ULPs build correctly.
