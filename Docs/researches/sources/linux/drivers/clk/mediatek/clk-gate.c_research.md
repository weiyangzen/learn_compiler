# Research: sources/linux/drivers/clk/mediatek/clk-gate.c

## Purpose
This file is the shared MediaTek clock-gate implementation used by many SoC leaf drivers. It converts `struct mtk_gate` table entries into `clk_hw` instances and supports several gate semantics: set/clear registers, inverted polarity, direct status-bit writes, and hardware-voter-backed gating.

## Important APIs/Data Structures
The main structure is `struct mtk_clk_gate`, which bundles the `clk_hw`, primary `regmap`, optional hardware-voter `regmap`, and the source `struct mtk_gate` description. Exported APIs are the operation tables (`mtk_clk_gate_ops_setclr`, `_inv`, `_no_setclr`, `_hwv_*`) plus `mtk_clk_register_gates()` and `mtk_clk_unregister_gates()`.

## Control Flow
Registration resolves the DT node to a regmap, optionally resolves a hardware-voter regmap, then iterates over every gate descriptor. Runtime enable/disable calls map to either set/clear writes, direct status-bit modification, or hardware-voter transactions with `regmap_read_poll_timeout_atomic()`; registration errors trigger rollback of previously created clocks.

## Dependencies
The file depends on CCF types, regmap/syscon, helper routines from `clk-mtk.h`, and optional hardware-voter lookup through `mtk_clk_get_hwv_regmap()`. It expects SoC tables to provide accurate register offsets, bit positions, parent names, and operation-table choices.

## Integration Points
Almost every Mediatek leaf driver in this subset routes through this file by supplying an `mtk_gate` array inside `mtk_clk_desc` or direct registration helpers. It is therefore the common execution path for audio, MM, VDEC, VENC, peripheral, and top-level gate clocks.

## Risks
The helper is generic enough that bad per-SoC metadata can silently invert enable semantics or hit the wrong register bank. The hardware-voter path also fails fast if a required voter regmap is missing, which is correct but can surprise platforms with incomplete DT descriptions.

## Test/Build Signals
Build signals are widespread because many platform objects link against these exports. Runtime signals include correct gate polarity, successful duplicate-ID detection, proper rollback on probe failure, and hardware-voter completion within the configured timeout.
