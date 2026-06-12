# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-common.h

## Purpose

This header provides the shared register-table representation and table-writing helpers used by QMP PHY drivers in this work item. It turns static initialization tables into logged MMIO writes, with optional lane filtering for multi-lane PHYs.

## Important APIs/Data Structures

- `struct qmp_phy_init_tbl` stores a register offset, value, debug name, and lane mask.
- `QMP_PHY_INIT_CFG()` creates a table entry that applies to all lanes.
- `QMP_PHY_INIT_CFG_LANE()` creates a table entry restricted to a caller-selected lane mask.
- `qmp_configure_lane()` writes table entries whose `lane_mask` intersects the requested lane mask.
- `qmp_configure()` applies a whole table by calling `qmp_configure_lane()` with mask `0xff`.

## Control Flow

- Callers pass a device, MMIO base, table pointer, count, and lane mask.
- A NULL table exits early.
- Each selected entry emits a debug log containing symbolic register name, offset, and value, then writes `val` to `base + offset`.
- There is no readback, delay, or masked update; those concerns must be handled by the caller or by table construction.

## Dependencies

- The header assumes kernel types and helpers such as `struct device`, `void __iomem`, `u8`, `dev_dbg()`, and `writel()` are already available through including source files.
- It is consumed directly by the listed QMP combo and MSM8996 PCIe drivers.

## Integration Points

- Static register arrays in `phy-qcom-qmp-combo.c` and `phy-qcom-qmp-pcie-msm8996.c` are expressed with these macros.
- Lane-specific programming is used where TX/RX tables need different writes for lane 1 and lane 2.
- Debug names are generated from macro arguments, which helps correlate table entries with register header symbols.

## Risks

- Full-register writes can clobber fields if table values are not authored for the whole register.
- No ordering barriers beyond `writel()` are added by the helper; callers that need readback flushing must do it separately.
- The `name` field is `char *` even though macro strings are immutable literals.
- Incorrect lane masks silently skip or duplicate register writes.

## Test/Build Signals

- Build signal is successful inclusion from QMP source files without duplicate type or helper definitions.
- Runtime signal is visible `dev_dbg()` output for each table write when dynamic debug is enabled.
- Hardware validation depends on callers reaching their later PHY-ready polls after table application.
