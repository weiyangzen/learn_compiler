# Research: sources/linux/arch/mips/lantiq/clk.h

## Purpose
- Declares the private Lantiq clock structure, a large table of hard-coded clock-rate constants, and the SoC-specific frequency helper prototypes used across the Lantiq platform code.

## Important APIs/Data Structures
- `struct clk` extends `struct clk_lookup` with cached rate data, optional valid-rate tables, PMU/sysctrl selectors, and callback hooks for enable/disable/activate/deactivate/reboot behavior.
- The header publishes a fixed vocabulary of rate constants such as `CLOCK_33M`, `CLOCK_125M`, `CLOCK_333M`, `CLOCK_600M`, and several clock-out frequencies.
- Prototype groups cover static clock registration and SoC-specific CPU/FPI/PPE frequency calculators for Danube, AR9, VR9, AR10, and GRX390.

## Control Flow
- This header contains no executable flow, but it defines the contract the generic clock wrapper and SoC-specific clock/setup files rely on.
- Rate tables in `struct clk.rates` are consumed by the generic `clk_set_rate()` and `clk_round_rate()` logic in `clk.c`.

## Dependencies
- Depends on `linux/clkdev.h` for the embedded lookup structure.
- Is consumed by multiple Lantiq C files that allocate clocks with `kzalloc_obj(struct clk)` and then register them through `clkdev_add()`.

## Integration Points
- This is the shared type definition tying together `arch/mips/lantiq/clk.c`, `falcon/sysctrl.c`, and `xway/sysctrl.c`/`gptu.c`.
- Its clock-rate constants encode hardware knowledge used in SoC init and device clock selection without consulting firmware.

## Risks
- Because these declarations are shared everywhere, a wrong callback field, bit definition, or clock-rate constant can distort platform timing and power-gating behavior system-wide.

## Test/Build Signals
- There are no direct runtime signals; correctness is reflected indirectly through successful compilation and sane rates/control paths in users of `struct clk`.
