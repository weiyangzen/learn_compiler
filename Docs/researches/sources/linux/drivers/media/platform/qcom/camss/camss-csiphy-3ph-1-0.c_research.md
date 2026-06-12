# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csiphy-3ph-1-0.c

## Purpose
This file implements the 3-phase CSIPHY hardware operations used by `camss-csiphy.c`, including version read, reset, interrupt clearing, settle-count calculation, Gen1 lane register programming, Gen2 table-driven lane programming, and SoC-specific lane-register table selection.

## Important APIs/Data Structures
`struct csiphy_lane_regs` describes table-driven writes with register address, data, delay, and parameter type. Large static tables such as `lane_regs_sdm845`, `lane_regs_sm8250`, `lane_regs_sc8280xp`, `lane_regs_qcm2290`, `lane_regs_sa8775p`, and newer SoC variants encode D-PHY tuning sequences. The exported `csiphy_ops_3ph_1_0` callback table provides `get_lane_mask`, `hw_version_read`, `reset`, `lanes_enable`, `lanes_disable`, `isr`, and `init`.

## Control Flow
`csiphy_init()` allocates per-device register metadata, sets common-control offsets, and selects the lane table based on `camss->res->version`. `csiphy_lanes_enable()` computes a settle count from link frequency and timer-clock rate, powers the common block, enables lane/common clocks, selects Gen2 table programming for newer versions, or Gen1 positional programming for older versions. Table programming substitutes settle-count bytes, skips DNP and currently skipped skew-calibration entries, and applies optional delays. The ISR copies common status bits into clear controls, toggles global clear, then clears the temporary clear registers.

## Dependencies
The file depends on `camss.h` for CAMSS version identifiers and on `camss-csiphy.h` for `struct csiphy_device` and ops contracts. It uses Linux MMIO helpers, delay helpers, bit macros, and IRQ return types.

## Integration Points
Generic CSIPHY streaming calls these callbacks after clocks, regulators, IRQ, and runtime PM have been enabled. Resource tables choose `csiphy_ops_3ph_1_0` for SoCs using this PHY generation. The selected lane-register table is coupled to SoC hardware revision and to the common register offsets expected by the PHY block.

## Risks
The lane tables are hardware-sensitive magic values; incorrect table choice or offset can prevent CSI reception without compile-time failures. `csiphy_settle_cnt_calc()` assumes valid timer-clock rate and link frequency, and table entries marked `CSIPHY_SKEW_CAL` are skipped with a TODO, so high-speed skew-sensitive links may need future support. Gen1 lane position calculations and Gen2 lane-mask semantics differ, so changes must preserve the expected mapping.

## Test/Build Signals
Build checks validate the callback table against `struct csiphy_hw_ops`. Runtime signals include debug hardware-version reads, lack of CSIPHY IRQ storms, successful sensor streaming at negotiated link frequencies, and stable capture across SoCs whose versions select different lane tables.
