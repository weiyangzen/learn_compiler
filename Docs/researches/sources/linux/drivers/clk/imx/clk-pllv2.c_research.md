# Research: sources/linux/drivers/clk/imx/clk-pllv2.c

**Purpose**
- Implements the older DPLL-style PLLv2 block used by MX5-era hardware.
- Supports rate calculation, rate programming, and simple lock-based prepare/unprepare handling.

**Important APIs/Data Structures**
- `struct clk_pllv2` is minimal and stores only the register base plus the standard `clk_hw`.
- Helper routines `__clk_pllv2_recalc_rate()` and `__clk_pllv2_set_rate()` centralize the DPLL math over the DP control/op/mfd/mfn registers.
- `imx_clk_hw_pllv2()` exports the constructor for SoC files.

**Control Flow**
- `recalc_rate()` reads the four main DPLL registers and evaluates the rate formula.
- `determine_rate()` reuses the internal set-rate math to produce a rounded rate without programming hardware.
- `prepare()` sets `UPEN` and polls the lock bit with a 1 ms timeout, while `unprepare()` clears `UPEN`.
- `set_rate()` computes `dp_op`, `dp_mfd`, and `dp_mfn`, forces the `dpdck0_2` path, and writes the new values directly.

**Dependencies**
- Depends on raw MMIO access, `udelay()`, and the generic clock framework.
- Pulls in `asm/div64.h` for the 64-bit rate calculations.

**Integration Points**
- Provides a reusable PLL object for older i.MX clock trees that model the MXC DPLL block directly.

**Risks**
- The code uses a fixed `mfd = 999999`, which is a policy choice rather than a hardware-discovered value.
- `determine_rate()` overloads `req->rate` with a negative error value on failure before returning success, which is unusual and potentially confusing to callers.
- There is no rollback if programming fails after partial register writes.

**Test/Build Signals**
- The file exports only the constructor and has no standalone platform driver.
- Runtime validation is successful lock acquisition after `prepare()` and sensible output rates after DPLL retuning.
