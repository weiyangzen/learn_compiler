# Research: sources/linux/drivers/pci/controller/mobiveil/pcie-mobiveil.c

## Purpose
This file contains the low-level common Mobiveil PCIe helper code. It implements paged CSR access, generic CSR read/write helpers, default link-up detection, inbound and outbound address translation programming, and link bring-up polling.

## Important APIs and Data Structures
The exported helpers are `mobiveil_csr_read()`, `mobiveil_csr_write()`, `mobiveil_pcie_link_up()`, `program_ib_windows()`, `program_ob_windows()`, and `mobiveil_bringup_link()`. They operate on `struct mobiveil_pcie` fields such as CSR base, APIO/PPIO window counts, configured window counters, platform device, and optional PAB ops.

## Control Flow
Paged CSR access first selects the high page bits in `PAB_CTRL` when an offset is beyond `PAGED_ADDR_BNDRY`, then accesses either the direct or paged offset. Read/write helpers validate alignment and access size before using byte/word/dword MMIO operations. Window programming checks the requested window count, calculates inverted size masks, writes low/high AXI and PCIe addresses, enables the window, and increments configured counters. Link bring-up polls `mobiveil_pcie_link_up()` ten times with 90 to 100 ms sleeps.

## Dependencies
The file depends on register definitions from `pcie-mobiveil.h`, PCI config return codes, platform-device logging, MMIO helpers, and optional platform-supplied `mobiveil_pab_ops`.

## Integration Points
`pcie-mobiveil-host.c` uses these helpers to initialize bridge command bits and translation windows. Platform wrappers can override link detection through `pcie->ops->link_up`; otherwise the default LTSSM register is used. The helpers are shared by both generic Mobiveil and Layerscape Gen4 code.

## Risks
Paged CSR selection is global to the CSR aperture, so concurrent access would require higher-level serialization if introduced. Window programming logs and returns without error on window exhaustion, so callers must avoid exceeding configured limits. Size programming assumes power-of-two size semantics through `~(size - 1)`.

## Test and Build Signals
Build signals include successful linking of exported helpers into Mobiveil host/platform drivers. Runtime signals include correct CSR reads across direct and paged offsets, expected outbound/inbound translation behavior, and link bring-up success before PCI host probing.
