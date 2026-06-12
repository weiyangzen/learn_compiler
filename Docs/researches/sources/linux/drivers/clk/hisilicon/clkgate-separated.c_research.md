# Research: sources/linux/drivers/clk/hisilicon/clkgate-separated.c

## Purpose
Implements a HiSilicon gate clock variant where enable, disable, and status live in three adjacent registers instead of a single read-modify-write register.

## Important APIs/Data Structures
`struct clkgate_separated` stores the enable-register base, target bit, flags, and optional lock. `hisi_register_clkgate_sep()` is the exported constructor, and `clkgate_separated_ops` provides enable/disable/is_enabled hooks.

## Control Flow
Enable and disable write a one-hot bit to the dedicated enable or disable address, then read the status register to flush/post the write. `is_enabled` reads the status register and tests the configured bit. Registration allocates the clock object, fills `clk_init_data`, points `enable` at the base register, and calls `clk_register()`.

## Dependencies
Depends on `clk.h`, Linux common clock provider APIs, MMIO access, and optional spinlock protection.

## Integration Points
Used through `hisi_clk_register_gate_sep()` in `clk.c`, especially by Hi6220 and Hi3670 clock description files where hardware exposes set/clear/status triplets.

## Risks
The stored `flags` field in `struct clkgate_separated` is not consumed by the ops, so only `clk_init_data.flags` and caller behavior matter. There is no timeout or explicit hardware-ack checking beyond a status read, which may be insufficient on slower or posted buses.

## Test/Build Signals
Runtime confirmation comes from successful enable/disable of peripherals backed by separated gate registers. The constructor is not exported, so build coverage is through internal linkage from the HiSilicon helper layer.
