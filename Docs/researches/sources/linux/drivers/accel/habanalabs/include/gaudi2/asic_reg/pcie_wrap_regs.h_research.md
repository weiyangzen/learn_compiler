# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_wrap_regs.h

## Purpose
This header defines the Gaudi2 PCIe wrapper register block around the core PCIe controller. It covers interrupt masking/generation, MSI-X gateway tables, VUART, local-bus gatewaying, illegal request handling, P2P routing tables, AXI split/drain behavior, PHY firmware access, and many wrapper-specific policy overrides.

## Important APIs/Data Structures
The file contains several strong families: interrupt mask and timer registers; `MSIX_GW*` and `MSIX_GW_TABLE_*` for MSI-X gateway programming; `VUART_*` and `MSI_GW_BLOCK`; illegal-LBW request capture registers; `LBW_GW_ADDR/DATA/GO/STATUS_*` arrays for a local bus gateway; large `P2P_TABLE_*` arrays with enable/requester/intr/terminate controls; wrapper-side AXI/PCIe override registers such as `PCIE_CACHE_OVR`, `PCIE_LOCK_OVR`, `PCIE_PROT_OVR`, `PCIE_{AR,AW}USER_OVR*`; and drain/termination registers such as `AXI_SPLIT_INTR_*`, `AXI_DRAIN_*`, `HBW_DRAIN_*`, `LBW_DRAIN_*`, plus base-address windows for PHY and core access.

## Control Flow
Typical wrapper flow is multi-stage: establish interrupt and MSI-X gateway behavior, optionally configure local-bus gateway or VUART access, set illegal-request and termination policy, program P2P tables if peer routing is needed, then tune AXI split/drain and PCIe override policy for steady-state operation. Debug and bring-up flows can also use the gateway arrays and PHY firmware SRAM address registers.

## Dependencies
This block complements `pcie_aux_regs.h` and `pcie_dbi_regs.h`. AUX handles sideband PCIe lifecycle control, DBI handles the core controller register space, and WRAP handles wrapper-specific translation, gateway, interrupt, and drain logic. It is also paired with `pcie_wrap_special_regs.h` for opaque private/secure storage.

## Integration Points
Host interrupt delivery, MSI-X remapping, local-bus access into PCIe-connected logic, P2P enablement, reset/drain sequencing, and wrapper debug tooling all integrate through this header. It is one of the main operational control blocks for the PCIe subsystem.

## Risks
This block is broad and safety-critical. Misprogramming P2P tables or local-bus gateways can redirect traffic unexpectedly; wrong drain or split settings can deadlock shutdown or error recovery; and wrapper-side override registers can subtly change AXI/PCIe ordering and protection semantics. The many table registers also invite indexing mistakes.

## Test/Build Signals
Build validation is only successful inclusion. Runtime signals would include working MSI-X delivery through gateway tables, sane local-bus gateway status, correct P2P routing, predictable illegal-request capture, and successful drain behavior during reset or teardown.
