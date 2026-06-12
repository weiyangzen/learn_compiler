# Research: sources/linux/drivers/clk/microchip/clk-core.c

## Purpose
This file implements the reusable common clock primitives for PIC32 SoCs: peripheral bus clocks, reference oscillators, system PLLs, system clock mux/divider handling, and the secondary oscillator. Board-specific PIC32 drivers assemble these primitives rather than reimplementing register logic.

## Important APIs/Data Structures
The file defines several per-clock state structures: `pic32_periph_clk`, `pic32_ref_osc`, `pic32_sys_pll`, `pic32_sys_clk`, and `pic32_sec_osc`, each linked back to a shared `pic32_clk_common`. Exported ops tables include `pic32_pbclk_ops`, `pic32_roclk_ops`, `pic32_spll_ops`, `pic32_sclk_ops`, `pic32_sclk_no_div_ops`, and `pic32_sosc_ops`. It also exports factory functions such as `pic32_periph_clk_register()` and `pic32_sys_clk_register()`.

## Control Flow
Each clock family encapsulates its own control flow. PBCLK handling polls readiness, computes the best divider, unlocks protected registers, writes the divider, and verifies the result. Reference oscillator code can choose parents, approximate fractional dividers via `roclk_calc_div_trim()`, program both divisor and trim registers, and coordinate divider switching with ACTIVE/DIVSW state bits. The SPLL path searches multiplier/output-divider combinations, refuses to retune the PLL if it is the active system-clock parent, unlocks protected registers, writes the new factors, and waits for lock. System clock code handles parent switching and optional slew-div updates, while the SOSC path simply gates the oscillator and polls ready status.

## Dependencies
The implementation depends on the Linux clock framework, delay and poll helpers, MMIO accessors, PIC32 protected-register helpers/macros from platform headers, and the shared declarations in `clk-core.h`. It also relies on a global `pic32_sclk_hw` pointer so the SPLL code can detect whether the system clock currently depends on the PLL being retuned.

## Integration Points
SoC-specific PIC32 drivers call the exported registration functions with `*_data` descriptors from `clk-core.h`. The file integrates with the protected system-key write mechanism, the NMI/failsafe logic in board drivers, and the standard common-clock consumer APIs. All parent naming conventions used in board descriptions must match the `clk_init_data` names passed here.

## Risks
Protected register sequencing is the central risk: missed unlocks, wrong polling conditions, or PLL reprogramming while SYSCLK depends on the PLL can destabilize the running system. Several rate-calculation paths approximate hardware constraints in software, especially REFO fractional trimming, so boundary cases can be hard to reason about. The code also mixes cached global state, spinlocks, and direct MMIO, which raises the cost of concurrent or out-of-band register modifications.

## Test/Build Signals
Build signals are successful export and linkage of all ops tables and registration helpers. Runtime validation should cover PBCLK rate changes, REFO parent/rate transitions, safe SYSCLK switching, SPLL lock behavior, and SOSC enable/ready handling on real hardware. Failures are likely to show up as stuck readiness polls, incorrect derived rates, or system instability during parent/PLL changes rather than as localized driver errors.
