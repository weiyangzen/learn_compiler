# Research: sources/linux/drivers/clk/mediatek/clk-mt2701-hif.c

## Purpose
This file implements the MT2701 HIFSYS clock domain. It exposes gates for USB PHY and PCIe-related clocks and pairs them with a simple reset-bank description for the high-speed I/O subsystem.

## Important APIs/Data Structures
Important local structures are `hif_cg_regs`, `hif_clks[]`, `clk_rst_desc`, and `hif_desc`. All functional gates use `mtk_clk_gate_ops_no_setclr_inv`, which matches the subsystem’s status-only, inverted gate behavior.

## Control Flow
The driver is fully table-based. `mtk_clk_simple_probe()` handles the `mediatek,mt2701-hifsys` match, registers the clocks listed in `hif_desc`, publishes the provider, and installs the reset description; teardown uses `mtk_clk_simple_remove()`.

## Dependencies
It depends on the shared MediaTek gate layer, MT2701 dt-binding IDs, and the MT2701 main clock tree for the `ethpll_500m_ck` parent feeding all listed USB/PCIe gates.

## Integration Points
The driver is an infrastructure provider for USB and PCIe consumers in MT2701 DTs. Its use of a reset descriptor means HIFSYS devices likely bind both clock and reset phandles to this same node.

## Risks
The all-inverted, no-setclr semantics are easy to mis-handle during debugging. The narrow parent selection also means instability in `ethpll_500m_ck` or a naming mismatch in the main clock tree would disable the whole HIF domain.

## Test/Build Signals
Key signals are successful provider and reset-controller registration and correct runtime acquisition of USB PHY and PCIe clocks. Any mismatch between gate polarity and consumer expectations would show up quickly as persistent link bring-up failures.
