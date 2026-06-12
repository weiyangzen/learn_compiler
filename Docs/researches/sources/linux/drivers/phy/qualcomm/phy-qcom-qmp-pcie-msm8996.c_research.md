# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcie-msm8996.c

## Purpose

This driver supports the MSM8996 QMP PCIe PHY block, which provides up to three PCIe PHY lanes sharing a common SERDES/common block. It applies QMP initialization tables, manages shared clocks/resets/regulators with reference counting, creates one generic PHY per child lane, and registers a fixed-rate PIPE clock provider for each lane.

## Important APIs/Data Structures

- `enum qphy_reg_layout` indexes common and PCS offsets that vary by PHY layout.
- `msm8996_pcie_serdes_tbl`, `msm8996_pcie_tx_tbl`, `msm8996_pcie_rx_tbl`, and `msm8996_pcie_pcs_tbl` are static register programming tables.
- `struct qmp_phy_cfg` describes number of PHYs, init tables, clock/reset/regulator lists, and register layout.
- `struct qmp_phy` stores per-lane PHY state: MMIO regions, PIPE clock, lane reset, index, and parent `qcom_qmp`.
- `struct qcom_qmp` stores shared clocks, resets, regulators, lane array, mutex, and common-block init count.
- `qmp_pcie_msm8996_ops` exposes combined `.power_on`/`.power_off` operations that internally perform init/exit and power sequencing.

## Control Flow

- Probe maps the shared SERDES resource, initializes bulk clocks/resets/regulators, validates child count against `num_phys`, allocates a lane array, creates each lane from child-node resources, registers each lane PIPE clock source, and registers an OF PHY provider.
- Per-lane creation maps child TX/RX/PCS resources, gets the child PIPE clock, gets the child lane reset, creates a generic PHY, and stores per-lane driver data.
- `qmp_pcie_msm8996_com_init()` reference-counts common resources. On first user it enables regulators, asserts/deasserts shared resets, enables bulk clocks, and powers the common block.
- `qmp_pcie_msm8996_serdes_init()` writes SERDES tables, clears common reset, starts SERDES/PCS, and polls common ready status.
- Power-on initializes SERDES, deasserts the lane reset, enables the lane PIPE clock, writes TX/RX/PCS tables, powers PCS, releases PHY reset, starts PCS with PLL-ready gating, and polls PCS status.
- Power-off disables the lane PIPE clock, resets/stops PCS, and powers down the lane. Exit asserts the lane reset and releases shared resources when the last lane exits.

## Dependencies

- Generic PHY framework, OF child-node resource mapping, clock provider framework, reset framework, regulator bulk APIs, MMIO accessors, delay helpers, and `readl_poll_timeout()`.
- `phy-qcom-qmp-common.h` supplies the table-writing helpers and table entry type.
- `phy-qcom-qmp.h` supplies shared QMP register offsets and bit definitions referenced by the tables and control path.

## Integration Points

- Device tree compatible is `qcom,msm8996-qmp-pcie-phy`.
- Each available child node represents one PCIe lane with TX/RX/PCS resources, a PIPE clock, a lane reset, and `clock-output-names` for the fixed PIPE clock provider.
- PCIe host/controller code consumes each child PHY through OF PHY lookup and receives the corresponding PIPE clock through the registered provider.

## Risks

- The common SERDES init is called from each lane power-on even when the common block is already enabled; shared sequencing relies on hardware tolerating repeated table writes/start operations.
- `qmp_pcie_msm8996_com_exit()` appears to set start/reset/power-down bits rather than fully reversing all common init state; changes need careful hardware review.
- If PCS polling fails, the error path disables the PIPE clock and asserts lane reset, but shared common resources remain until the wrapper calls exit.
- Child-node resource ordering is fixed and undocumented outside comments; incorrect device tree ordering maps TX/RX/PCS incorrectly.

## Test/Build Signals

- Build signal is successful module registration as `qcom-qmp-msm8996-pcie-phy`.
- Probe validation should cover one, two, and three available child lanes, each with pipe clock provider registration.
- Runtime validation is PCIe link training per lane and correct behavior when multiple lanes initialize and exit in different orders.
- Failure signals include common ready timeout, lane PCS initialization timeout, PIPE clock enable failure, and missing child reset/clock-output names.
