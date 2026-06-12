# Research: sources/linux/drivers/clk/mmp/clk-apmu.c

## Purpose
This file implements a simpler Marvell MMP APMU peripheral clock helper for devices controlled by enable bits in APMU registers. It provides a reusable clock gate abstraction for AXI/peripheral domains that do not need the richer APBC sequencing.

## Important APIs/Data Structures
The runtime object is `struct clk_apmu`, storing the register base, enable mask, optional reset mask placeholder, and optional spinlock. The exported constructor is `mmp_clk_register_apmu()`, and the behavior is carried by `clk_apmu_ops` with `enable` and `disable` callbacks.

## Control Flow
`clk_apmu_enable()` acquires the optional lock, reads the register, ORs in the enable mask, writes the result back, and releases the lock. `clk_apmu_disable()` performs the inverse AND-with-inverted-mask sequence. Registration simply allocates the state object, fills a `clk_init_data`, and calls `clk_register()`.

## Dependencies
It depends on the common clock framework, MMIO helpers, slab allocation, and the MMP internal clock header `clk.h`. There is no polling or delay logic because the hardware contract is just a gate bit.

## Integration Points
MMP SoC clock provider files use this helper when wiring clocks for devices controlled through APMU registers. The returned `struct clk` plugs into the standard Linux clock tree with an optional parent clock relationship.

## Risks
The file is simple, but the lack of readiness polling or reset sequencing means it assumes hardware reacts synchronously to the enable bit. If a given APMU-controlled block actually needs delays or reset handling, this helper would be insufficient and could produce intermittent bring-up failures. The unused `rst_mask` field also hints that future hardware variants may want semantics this implementation does not yet provide.

## Test/Build Signals
Build validation is limited to successful use by SoC-specific MMP providers. Runtime validation should confirm that devices behind these clocks become accessible after enable and quiesce correctly after disable, especially when multiple bits share the same register and require caller-supplied locking.
