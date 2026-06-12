# Research: sources/linux/drivers/infiniband/hw/qedr/Kconfig

## Purpose
This Kconfig fragment defines the `INFINIBAND_QEDR` build option for the QLogic FastLinQ/QED RDMA provider. It controls whether the qedr RoCE/iWARP low-level InfiniBand-over-Ethernet driver is built.

## Important APIs/Data Structures
- `config INFINIBAND_QEDR`: tristate symbol for building the driver built-in, as a module, or not at all.
- `depends on 64BIT && QEDE` and `depends on PCI`: require a 64-bit PCI system and the QEDE Ethernet/QED stack.
- `select QED_LL2`, `select QED_OOO`, and `select QED_RDMA`: force required lower-layer QED capabilities when qedr is selected.

## Control Flow
There is no runtime control flow. During kernel configuration, enabling `INFINIBAND_QEDR` selects required QED support symbols and exposes the driver to Kbuild through the qedr Makefile.

## Dependencies
- Requires the QEDE network driver stack, PCI support, and a 64-bit architecture.
- Selects QED LL2, out-of-order, and RDMA support because the qedr source files call LL2 packet APIs, iWARP/RDMA hardware operations, and QED common services.

## Integration Points
- The symbol is consumed by `sources/linux/drivers/infiniband/hw/qedr/Makefile` as `obj-$(CONFIG_INFINIBAND_QEDR)`.
- The resulting module registers with the QEDE RDMA client interface from `main.c`.
- The help text documents the driver as a low-level InfiniBand-over-Ethernet provider for QLogic QED HCAs.

## Risks
- `select` can force lower-level features without prompting for their own dependencies; dependency correctness must be maintained in the QED symbols.
- The visible prompt says RoCE, while the source also contains iWARP paths, so configuration descriptions can lag actual protocol support.
- Missing dependency updates will surface as build failures in `main.c`, `qedr_iw_cm.c`, or `qedr_roce_cm.c` when QED or networking APIs are unavailable.

## Test/Build Signals
- Kconfig test: `INFINIBAND_QEDR=m` should select `QED_LL2`, `QED_OOO`, and `QED_RDMA` and build `qedr.ko` on a 64-bit PCI/QEDE-enabled configuration.
- Negative build test: disabling `QEDE`, `PCI`, or 64-bit support should hide or disable the symbol.
- Module metadata should report the qedr driver when the symbol is built as a module.
