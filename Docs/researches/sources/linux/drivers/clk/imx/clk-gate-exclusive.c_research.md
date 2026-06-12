# Research: sources/linux/drivers/clk/imx/clk-gate-exclusive.c

## Purpose
Implements a gate clock that may only be enabled when a defined set of sibling gate bits in the same register are clear.

## Important APIs/Data Structures
`struct clk_gate_exclusive` extends `struct clk_gate` with `exclusive_mask`. The exported constructor is `imx_clk_hw_gate_exclusive()`.

## Control Flow
Enable reads the register, rejects the operation with `-EBUSY` if any mutually exclusive bits are already set, and otherwise delegates to the generic gate enable logic. Disable and is_enabled are simple pass-throughs to generic gate ops.

## Dependencies
Depends on common gate APIs, MMIO, and the shared `imx_ccm_lock`.

## Integration Points
Useful in SoC drivers where hardware multiplexes a resource through mutually exclusive gate bits and the common clock framework alone cannot express that policy.

## Risks
The exclusivity check is a single register read before enabling, so it does not coordinate with other writers outside the shared lock domain. A bad `exclusive_mask` can either overconstrain the clock or miss real conflicts.

## Test/Build Signals
Build signal is the exported constructor. Runtime signal is predictable `-EBUSY` when incompatible sibling gates are active.
