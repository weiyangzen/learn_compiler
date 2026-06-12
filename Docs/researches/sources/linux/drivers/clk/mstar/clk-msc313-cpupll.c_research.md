# Research: sources/linux/drivers/clk/mstar/clk-msc313-cpupll.c

## Purpose
- Implements the undocumented MSC313 CPU PLL clock as a programmable common-clock provider, including rate readback and rate switching through LPF-related registers.

## Important APIs/Data Structures
- `struct msc313_cpupll` stores the register base and `clk_hw`.
- `msc313_cpupll_reg_read32()` and `msc313_cpupll_reg_write32()` assemble/disassemble the hardware’s split 16-bit register pairs.
- `msc313_cpupll_setfreq()` performs the vendor-derived LPF programming sequence and waits for the lock bit.

## Control Flow
- Probe maps the register block, copies the current hardware frequency from `REG_CURRENT` into the LPF low register, registers the clock, and publishes a simple OF provider.
- `recalc_rate` converts the programmed divider-like register value into a frequency.
- `determine_rate` computes a register value for the request and then nudges it downward until the rounded rate no longer overshoots.
- `set_rate` computes the register encoding and executes the LPF transition sequence.

## Dependencies
- Uses platform bus, OF address helpers, and the common clock framework.

## Integration Points
- Exposed to DT via `builtin_platform_driver()` for `mstar,msc313-cpupll`.
- Assumes a single unnamed parent clock at index 0.

## Risks
- The entire hardware model is reverse-engineered and explicitly described as uncertain, so register semantics may be incomplete.
- Lock wait is a busy loop with a nanosecond timeout threshold; misbehaving hardware only yields a log message, not a hard error propagation from `set_rate`.

## Test/Build Signals
- Build signal: builtin platform driver, not a module.
- Runtime signal: `timeout waiting for LPF_LOCK` is the main failure indicator during rate transitions.
