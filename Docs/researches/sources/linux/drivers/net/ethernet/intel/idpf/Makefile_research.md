# Research: sources/linux/drivers/net/ethernet/intel/idpf/Makefile

## Purpose

This Makefile lists the object files that compose the IDPF driver and ties them to Kconfig symbols. It is the build aggregation point for the IDPF module.

## Important APIs/Data Structures

- `obj-$(CONFIG_IDPF) += idpf.o` builds the combined driver object.
- Base objects include control queue, device ops, ethtool, IDC, library, main, Tx/Rx, virtchnl, and VF-device support.
- Conditional objects: `idpf_singleq_txrx.o` for `CONFIG_IDPF_SINGLEQ`, and PTP objects for `CONFIG_PTP_1588_CLOCK`.
- XDP and XSK objects are always included when IDPF is built.

## Control Flow

There is no runtime control flow. Kbuild expands the `idpf-y` and conditional `idpf-*` lists according to configuration symbols and links them into `idpf.o`.

## Dependencies

This file depends on Kconfig symbols from `Kconfig` and kernel PTP configuration. It assumes all listed C files provide the symbols referenced by the driver.

## Integration Points

The build list ensures `idpf_controlq.c`, `idpf_controlq_setup.c`, and `idpf_dev.c` from this work item are linked into the main driver. It also brings in related files outside this work item, such as `idpf_main.c`, `idpf_lib.c`, and `idpf_virtchnl.c`.

## Risks

Removing a required object from `idpf-y` would cause link failures or missing runtime functionality. Adding a feature without updating this file can leave code unbuilt. Conditional PTP and single-queue objects must match the preprocessor/config expectations in headers and call sites.

## Test/Build Signals

Run kernel builds with `CONFIG_IDPF`, `CONFIG_IDPF_SINGLEQ`, and `CONFIG_PTP_1588_CLOCK` combinations. Linker errors are the primary signal for missing objects; feature-specific smoke tests confirm conditional files are included.
