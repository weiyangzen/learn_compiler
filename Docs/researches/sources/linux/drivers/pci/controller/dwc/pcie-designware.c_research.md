# Research: sources/linux/drivers/pci/controller/dwc/pcie-designware.c

## Purpose
This file is the shared DesignWare PCIe core helper layer used by both host and endpoint drivers. It handles resource discovery, DBI/DBI2/iATU/eDMA access, capability search/removal, version/type detection, link configuration/status, iATU programming, eDMA probing, L1SS hiding, common link setup, and parent-bus address offset diagnostics.

## Important APIs/Data Structures
Important exported helpers include `dw_pcie_get_resources()`, `dw_pcie_version_detect()`, capability find/remove helpers, DBI read/write helpers, `dw_pcie_prog_outbound_atu()`, `dw_pcie_prog_inbound_atu()`, `dw_pcie_prog_ep_inbound_atu()`, `dw_pcie_disable_atu()`, `dw_pcie_wait_for_link()`, `dw_pcie_link_up()`, `dw_pcie_upconfig_setup()`, `dw_pcie_iatu_detect()`, `dw_pcie_edma_detect()`, `dw_pcie_edma_remove()`, `dw_pcie_hide_unsupported_l1ss()`, `dw_pcie_setup()`, and `dw_pcie_parent_bus_offset()`.

Static tables define standard clock and reset names. VSEC ID tables support PTM discovery. The code also uses flags/capabilities on `struct dw_pcie`, such as `REQ_RES`, `IATU_UNROLL`, and `CDM_CHECK`.

## Control Flow
Resource discovery maps DBI, DBI2, iATU, eDMA, and optional ELBI regions; when `REQ_RES` is set, it also requests standard clocks/resets and reset GPIO. Version detection reads DWC version/type registers when available. Capability helpers traverse standard and extended PCI capability lists, including vendor-specific capabilities.

iATU programming validates window indices, alignment, size, and region limits, writes base/limit/target/control registers, and polls for enable. iATU detection determines viewport vs unrolled mode, probes outbound/inbound counts, and records alignment/limit. Link setup sets max speed, N_FTS values, CDM check, DLL enable, and max link width. Link wait polls `dw_pcie_link_up()` and classifies no-device, inactive-device, and timeout LTSSM states.

eDMA detection locates legacy/unrolled/HDMA mapping, validates channel and IRQ counts, allocates LLP memory, and probes the eDMA device without failing when eDMA is absent.

## Dependencies
The file depends on platform resources, OF properties, clocks, resets, GPIO, DMA/eDMA APIs, PCI capability helpers, DWC register definitions, and glue-provided optional DBI/link/cpu-address callbacks.

## Integration Points
All generic DWC host/endpoint code and the platform glue drivers call into this file. Glue drivers can override DBI operations, link detection/start/stop, CPU address fixups, and resource requirements through `struct dw_pcie_ops` and capability bits.

## Risks
iATU alignment and region-limit validation are strict; bad DT ranges or region sizing can fail host/EP setup. Parent-bus offset warnings indicate broken or redundant DT address translations. L1SS is hidden unless glue opts in, preventing unsupported low-power states. The source snapshot shows duplicated statements in VSEC/eDMA code and a duplicated sentence in comments, which are build/review signals.

## Test/Build Signals
Build with representative host and endpoint glue drivers, eDMA enabled, and different DWC versions. Runtime signals include version/type logs, iATU window count/alignment logs, eDMA channel logs or graceful absence, link-up Gen/width log, parent-bus-offset warnings only where expected, correct capability removal, and successful outbound/inbound iATU programming across MEM/IO/BAR/MSI paths.
