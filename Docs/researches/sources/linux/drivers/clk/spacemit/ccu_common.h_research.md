# Research: sources/linux/drivers/clk/spacemit/ccu_common.h

## Purpose
This header defines the shared base types and helper macros that all SpacemiT CCU clock implementations build on. It standardizes how per-clock objects store register addresses, regmap pointers, and the embedded `struct clk_hw`.

## Important APIs/Data Structures
`struct ccu_common` is the core abstraction; it stores the active regmap pair, either `reg_ctrl/reg_fc` metadata for mix and DDN clocks or `reg_swcr1/2/3` metadata for PLLs, plus the embedded `clk_hw`. `struct spacemit_ccu_data` is the per-compatible payload passed through OF matching, and `ccu_read()` / `ccu_update()` wrap regmap access against the register members stored in `ccu_common`.

## Control Flow
This file is declarative rather than executable. Its most important runtime effect is that helper drivers cast a `clk_hw` back to `struct ccu_common` with `hw_to_ccu_common()` and then use the stored register metadata for reads, writes, and lock polling.

## Dependencies
It depends on Linux clock-provider types, platform devices, and `regmap`. Every SpacemiT helper C file includes this header directly or transitively.

## Integration Points
`spacemit_ccu_probe()` accepts a `struct spacemit_ccu_data *`, and all macro-generated clocks in `ccu_ddn.h`, `ccu_mix.h`, and `ccu_pll.h` embed `struct ccu_common`. The union layout lets one probe path serve PLL, divider, mux, gate, and DDN objects without separate registration code per type.

## Risks
The `union` in `struct ccu_common` is compact but easy to misuse: a clock implementation must read only the register fields that match its type. The accessor macros also assume all regmap calls succeed; they do not surface read failures, so hardware access problems degrade into bad values rather than explicit per-read errors.

## Test/Build Signals
This header has no standalone runtime behavior, so signals are indirect: includers must compile cleanly, and macro-generated clocks must register and access the intended registers at runtime. Breakage usually appears as type mismatches, missing structure fields, or incorrect register accesses in downstream CCU files.
