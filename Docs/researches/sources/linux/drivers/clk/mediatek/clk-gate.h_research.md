# Research: sources/linux/drivers/clk/mediatek/clk-gate.h

## Purpose
This header defines the shared description format for MediaTek gate clocks and exposes the common gate registration helpers. It is the contract most leaf clock drivers in this directory use to describe their register layout, bit positions, parent links, and gate semantics.

## Important APIs/Data Structures
Key types are `struct mtk_gate_regs` and `struct mtk_gate`. Important APIs are the exported `clk_ops` variants for normal, inverted, no-setclr, and hardware-voter gates, plus `mtk_clk_register_gates()` and `mtk_clk_unregister_gates()`. The `GATE_MTK_FLAGS` and `GATE_MTK` macros are the standard table-construction helpers used throughout the subtree.

## Control Flow
The header shapes control flow by making SoC files declare static `mtk_gate_regs` banks and `mtk_gate` arrays, then pass them to the shared registration code. The selected `clk_ops` pointer in each table entry determines whether runtime enable uses clearing, setting, direct bit twiddling, or HWV polling.

## Dependencies
It relies on CCF forward declarations, common integer types, and implementation support from `clk-gate.c`. Most users also pair it with `clk-mtk.h`, which provides `mtk_clk_desc`, dummy-gate helpers, and other registration infrastructure.

## Integration Points
This header is included by nearly every SoC-specific leaf driver in the listed subset. It is the common vocabulary that lets `mtk_clk_simple_probe()` consume many different subsystem clock tables without per-driver boilerplate.

## Risks
Because the macros are compact, it is easy for a caller to encode the wrong parent clock name, bit shift, or operation table while still compiling successfully. HWV-capable entries are especially sensitive because they require both normal and voter register descriptions to be coherent.

## Test/Build Signals
Successful compilation of the many leaf drivers is the first signal that the header remains stable. Runtime validation comes from correct gate registration, expected parent relationships, and the absence of inverted or stuck enable behavior in consumers.
