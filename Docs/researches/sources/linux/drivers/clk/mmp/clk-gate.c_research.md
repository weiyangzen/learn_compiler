# Research: sources/linux/drivers/clk/mmp/clk-gate.c

## Purpose
- Provides an MMP-specific gate clock implementation for registers where enable and disable encodings are wider or asymmetric instead of a single bit.

## Important APIs/Data Structures
- `struct mmp_clk_gate` stores register address, mask, enable value, disable value, optional delay flag, and optional lock.
- `mmp_clk_gate_ops` implements `enable`, `disable`, and `is_enabled`.
- `mmp_clk_register_gate()` allocates and registers the clock.

## Control Flow
- `mmp_clk_gate_enable()` read-modify-writes the target register so masked bits match `val_enable`.
- `mmp_clk_gate_disable()` performs the analogous write using `val_disable`.
- `mmp_clk_gate_is_enabled()` compares the masked register value with the enable encoding.
- If `MMP_CLK_GATE_NEED_DELAY` is set, enable waits for two parent-clock cycles via `udelay(2000000 / rate)`.

## Dependencies
- Uses the common clock framework, MMIO helpers, delay helpers, and optional spinlocks.
- Shares types and registration prototypes from `clk.h`.

## Integration Points
- Used heavily by SoC clock-description files to register APBC/APMU gates and other composite leaves.

## Risks
- Delay calculation assumes a nonzero clock rate; a bad parent rate can yield a divide-by-zero-style failure path.
- Hardware semantics depend on correct `mask`, `val_enable`, and `val_disable` descriptors from callers.

## Test/Build Signals
- Build signal: helper object compiled into MMP clock support, not directly instantiated from DT.
- Runtime signal: allocation or registration failures return standard `ERR_PTR()` values to caller setup code.
