# Research: sources/linux/drivers/infiniband/hw/bng_re/Kconfig

## Purpose

This Kconfig file defines the `INFINIBAND_BNG_RE` option for Broadcom next-generation RoCE HCA support. It controls whether the `bng_re` RDMA driver is built into the kernel, built as a module, or omitted.

## Important APIs/Data Structures

- Defines `config INFINIBAND_BNG_RE` as a `tristate`.
- User-visible prompt is `"Broadcom Next generation RoCE HCA support"`.
- Declares dependencies on `64BIT`, `INET`, `DCB`, and `BNGE`.
- Help text says the driver supports Broadcom next-generation 50/100/200/400/800 gigabit RoCE HCAs and the module name is `bng_re`.

## Control Flow

During kernel configuration, the symbol becomes selectable only when all dependencies are satisfied. If selected as `y` or `m`, the parent hardware Makefile descends into `bng_re/`, and the local Makefile builds the module object.

## Dependencies

The driver requires a 64-bit kernel, networking/IP support, DCB support, and the Broadcom `BNGE` Ethernet driver/support layer. Those dependencies match the implementation's reliance on auxiliary devices, BNGE HWRM messaging, and RoCE over Ethernet facilities.

## Integration Points

This option is consumed by `sources/linux/drivers/infiniband/hw/Makefile` and `sources/linux/drivers/infiniband/hw/bng_re/Makefile`. It also gates user/module exposure of the `bng_re` auxiliary RDMA driver.

## Risks

Missing dependency coverage can produce build failures or runtime probe failures if required BNGE headers, auxiliary-device support, or networking features are unavailable. Overly strict dependencies can hide the driver from valid configurations.

## Test/Build Signals

Configuration tools should expose this option only when `64BIT`, `INET`, `DCB`, and `BNGE` are enabled. With the symbol set to `m`, the expected module is `bng_re.ko`; with `y`, the driver should link into the kernel image through the RDMA hardware build.
