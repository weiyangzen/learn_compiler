# Research: sources/linux/drivers/soc/mediatek/mtk-regulator-coupler.c

## Purpose
This file implements a MediaTek-specific regulator coupler for GPU and SRAM voltage relationships on selected SoCs.

## Important APIs/Data Structures
`struct mediatek_regulator_coupler` wraps a generic `struct regulator_coupler` and tracks the SRAM regulator device. The coupler callbacks are `mediatek_regulator_attach()`, `mediatek_regulator_detach()`, and `mediatek_regulator_balance_voltage()`.

## Control Flow
At `arch_initcall()` time, the driver registers the coupler only on MT8183, MT8186, MT8188, or MT8192 machines. During attachment it accepts at most two coupled regulators, remembers the SRAM regulator by name, and handles VGPU names. During balancing, direct SRAM voltage changes are rejected after first enable; VGPU changes first raise SRAM within spread constraints, then balance the target regulator.

## Dependencies
The file depends on the regulator core coupler API, regulator constraints, OF machine compatibility checks, and suspend-state-aware regulator helpers.

## Integration Points
The regulator core calls this coupler for coupled VGPU/VSRAM regulators on supported MediaTek SoCs. It works with constraints supplied by regulator descriptors and device tree.

## Risks
Matching is name-based (`sram`, `vgpu`, `Vgpu`), so unusual regulator names can bypass the coupler. The implementation explicitly supports only two-regulator GPU/SRAM coupling; other coupling topologies fall through to other couplers. Incorrect `max_spread`, min, or max constraints can produce failed voltage changes.

## Test/Build Signals
Build is controlled by `CONFIG_MTK_REGULATOR_COUPLER`. Runtime signals include coupler registration on supported machines, attach callbacks for VGPU/VSRAM pairs, and successful voltage transitions that keep SRAM at or above the target spread.
