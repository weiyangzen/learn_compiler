# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_pci_pll_regs.h

## Purpose
This header maps the pSOC PLL block associated with the PCI clock domain. It provides the same programmable PLL and divider structure seen in the eMMC and MME PLL headers, but targeted at clocks required for PCI-related logic.

## Important APIs/Data Structures
The main API is the `mmPSOC_PCI_PLL_*` namespace. It includes base PLL tuning registers, lock/loss and bypass controls, data-change and reset registers, four output-divider programming lanes with busy indicators, a clock gater and relaxed clock registers, and reference-based stability monitors.

## Control Flow
The hardware flow is inferred as base-ratio programming, optional reset or staged update, divider programming, lock/busy polling, and final clock distribution. The threshold and frequency-calculation registers indicate a follow-up verification path after the PLL is brought online.

## Dependencies
This block depends on the PCI-side clock consumers and on external logic that knows valid field values and sequencing requirements. It also shares conceptual dependency with the PCIe bring-up path, since a bad PCI PLL configuration could prevent downstream link training or controller access.

## Integration Points
The strongest integration point is PCIe/PCI infrastructure: controller clocks, wrapper logic, and possibly PHY-adjacent logic may depend on this PLL. Monitoring and gating registers also integrate with suspend/resume or recovery flows where the PCI clock domain must be cleanly stopped and restarted.

## Risks
Clock-domain programming is inherently risky, and the PCI domain is especially sensitive because access to the device may depend on it. Partial divider updates, misuse of lock bypass, or overly permissive gating changes could create failures that appear elsewhere in the PCIe stack rather than in the PLL code itself.

## Test/Build Signals
Build-time confidence is just macro availability. Runtime signals would include expected lock and stability status, successful PCI-side bring-up after programming, and absence of repeated clock-loss or busy conditions while link training and PCI traffic proceed.
