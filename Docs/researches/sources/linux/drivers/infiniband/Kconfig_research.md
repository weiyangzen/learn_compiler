# Research: sources/linux/drivers/infiniband/Kconfig

## Purpose
This Kconfig file defines the top-level InfiniBand/RDMA subsystem configuration, core userspace interfaces, address translation/CM support, on-demand paging, and includes hardware, software, and upper-layer protocol Kconfig files.

## Important APIs/Data Structures
- `menuconfig INFINIBAND` enables the subsystem and selects shared dependencies such as DMA buffers, IRQ poll, and DIMLIB.
- `INFINIBAND_USER_MAD` enables userspace MAD support.
- `INFINIBAND_USER_ACCESS` enables userspace verbs and communication manager access.
- `INFINIBAND_USER_MEM` and `INFINIBAND_ON_DEMAND_PAGING` gate memory registration and ODP support.
- `INFINIBAND_ADDR_TRANS` and `INFINIBAND_ADDR_TRANS_CONFIGFS` enable RDMA CM/address translation and configfs integration.

## Control Flow
There is no runtime control flow. The file gates which RDMA core, hardware, software, and ULP components are visible and buildable. Nested `source` statements include many provider and protocol Kconfig files when InfiniBand is enabled.

## Dependencies
Top-level dependencies include I/O memory, DMA, networking, INET, and not ALPHA. User memory requires MMU, ODP selects MMU notifier, interval tree, and HMM mirror. Hardware driver menus are skipped under UML for most providers.

## Integration Points
These symbols drive `drivers/infiniband/Makefile` and `drivers/infiniband/core/Makefile`, especially core, user MAD, uverbs, RDMA CM, and configfs objects. The sourced Kconfig files integrate vendor hardware drivers, software RDMA drivers, and ULPs such as IPoIB, SRP, iSER, and RTRS.

## Risks
Configuration dependencies here are broad and can cause build breakage if a selected core feature lacks a required dependency. The `if INFINIBAND_USER_ACCESS || !INFINIBAND_USER_ACCESS` condition is always true and serves as a structural wrapper, which can be confusing. ConfigFS constraints must avoid built-in/module mismatches.

## Test/Build Signals
Test allmodconfig/allyesconfig coverage, minimal `INFINIBAND=y`, userspace access enabled/disabled, address translation disabled, ODP enabled, and UML builds to verify menu gating.
