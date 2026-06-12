# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_regs.h

## Purpose
This header assigns MMIO offsets for the PCI north-router block used by Goya. It describes where software configures bandwidth credits, split-transaction behavior, address filters, a small regulator interface, and optional scrambling features for traffic entering or leaving the PCI-side interconnect path.

## Important APIs/Data Structures
The exported interface is the `mmPCI_NRTR_*` macro namespace. Major register families are `HBW_MAX_CRED` and `LBW_MAX_CRED`, debug arbitration snapshots and maxima, ten `SPLIT_COEF_*` entries plus split configuration and timeout registers, eight HBW range mask/base pairs, sixteen LBW range mask/base pairs, the `RGLTR` command/result triplet, and the terminal `SCRAMB_EN` and `NON_LIN_SCRAMB` controls.

## Control Flow
The file encodes a hardware-oriented flow rather than software logic. Initialization code would first establish credit budgets, then load split coefficients and rate-limiting policy, then program HBW/LBW address ranges, and finally enable optional regulator or scrambling controls. Diagnostic code would later read the debug arbiter registers, range-hit indicators, and regulator result registers to understand live routing behavior.

## Dependencies
Field-level use depends on `pci_nrtr_masks.h`, which gives meaning to the packed bits stored at these offsets. The block also depends conceptually on the rest of the Goya interconnect, because the range and credit registers only matter when upstream PCIe and downstream fabric blocks are actively exchanging traffic.

## Integration Points
These offsets are likely consumed by low-level bring-up, PCIe path tuning, debug dump, and performance characterization code. The range windows tie this block to host-visible or local address decoding, while the split-coefficient and timeout registers tie it to congestion-control or QoS logic in the surrounding router fabric.

## Risks
Several register arrays are indexed by convention rather than structure, so off-by-one bugs can program the wrong route window or timeout slot. The split between HBW high/low address words and the larger LBW table count increases the chance of partial updates. The presence of regulator command/result registers also implies polling or completion ordering that, if ignored, could lead to stale status reads.

## Test/Build Signals
The build signal is that generated macro names resolve cleanly in compilation units. Runtime validation would include successful readback of programmed credits and range entries, sensible `*_RANGE_HIT` activity during test traffic, stable split timeout behavior, and expected values in the regulator result registers after enablement.
