# Research: sources/linux/drivers/pci/controller/cadence/pcie-cadence-hpa.c

## Purpose
This file contains common Cadence HPA controller helpers shared by HPA host and future endpoint paths: link-up detection, detect-quiet timing configuration, and outbound address translation programming.

## Important APIs and Data Structures
Exported APIs are `cdns_pcie_hpa_link_up()`, `cdns_pcie_hpa_detect_quiet_min_delay_set()`, `cdns_pcie_hpa_set_outbound_region()`, and `cdns_pcie_hpa_set_outbound_region_for_normal_msg()`. These operate on `struct cdns_pcie`, using HPA register-bank accessors and HPA address translation macros.

## Control Flow
Link-up reads the PHY debug status register in `REG_BANK_IP_REG` and checks bit 0. Detect-quiet modifies `CDNS_PCIE_HPA_PHY_LAYER_CFG0` to set the minimum Detect.Quiet delay to 2 ms. Outbound region setup rounds the requested size up to a power of two, enforces a minimum 256-byte aperture encoding, writes PCI address registers, chooses memory or IO descriptor type, supplies bus/devfn fields explicitly in RC mode, writes CPU address registers, and sets control bits. Normal-message setup is similar but uses the normal-message descriptor type and a fixed 128 KiB aperture.

## Dependencies
The helpers depend on HPA register definitions and `cdns_pcie_hpa_readl()`/`cdns_pcie_hpa_writel()` inline accessors from `pcie-cadence.h`. They do not perform platform resource mapping; callers must initialize `reg_base`, `is_rc`, and register-bank offsets.

## Integration Points
`pcie-cadence-host-hpa.c` calls these helpers for link setup and outbound windows. Sky1 uses them indirectly through HPA host setup. Endpoint support would use the same region helper with `pcie->is_rc` false, relying on captured bus/device numbers and explicit function numbers.

## Risks
Size zero would underflow the `fls64(size - 1)` calculation, so callers must pass valid nonzero windows. RC mode requires correct bus numbers and devfn zeroing; wrong values affect requester identity. Unlike LGA outbound setup, this helper does not apply a `cpu_addr_fixup` callback, so platforms needing address masking must handle it before calling or extend the code.

## Test and Build Signals
Build comes from Cadence HPA support. Runtime signals are link-up polling, successful config/memory/IO/message outbound transactions, and SoC-specific validation that CPU and PCI addresses are encoded as expected.
