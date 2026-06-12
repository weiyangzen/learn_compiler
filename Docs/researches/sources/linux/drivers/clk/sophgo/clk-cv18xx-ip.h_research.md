# Research: sources/linux/drivers/clk/sophgo/clk-cv18xx-ip.h

## Purpose
Declares the CV18xx IP-style clock object types and the macros used to instantiate static gate/divider/mux/audio clock definitions in the main CV1800 driver.

## Important APIs/Data Structures
- Clock wrapper structs:
  - `struct cv1800_clk_gate`
  - `struct cv1800_clk_div`
  - `struct cv1800_clk_bypass_div`
  - `struct cv1800_clk_mux`
  - `struct cv1800_clk_bypass_mux`
  - `struct cv1800_clk_mmux`
  - `struct cv1800_clk_audio`
- Instantiation macros such as `CV1800_GATE`, `CV1800_DIV`, `CV1800_BYPASS_DIV`, `CV1800_MUX`, `CV1800_BYPASS_MUX`, `CV1800_MMUX`, and `CV1800_ACLK`.
- External `clk_ops` declarations for each supported clock class.

## Control Flow
The header supports compile-time construction rather than runtime logic. The macros populate `clk_hw.init` metadata, gate bits, divider fields, mux selectors, bypass bits, and mapping tables, allowing `clk-cv1800.c` to declare large static clock inventories with minimal hand-written boilerplate.

## Dependencies
- Includes `clk-cv18xx-common.h` for shared register-field and common-clock definitions.
- Depends on standard CCF init macros such as `CLK_HW_INIT_PARENTS_DATA`.

## Integration Points
- Primary internal interface between the large table file `clk-cv1800.c` and the runtime operation implementation in `clk-cv18xx-ip.c`.
- Encodes special forms such as fixed-dividers, bypass parents, and dual-bank MMUX routing.

## Risks
- Macro abstraction hides the final object shape; debugging initialization mistakes often requires expanding several nested macros mentally.
- Parent-order semantics are critical for bypass and MMUX objects, and the header leaves correctness to the caller’s parent arrays and translation tables.

## Test/Build Signals
- Build signal: static clock-definition template library for the CV18xx driver family.
- No tests or runtime code exist here; validation depends on successful registration and correct behavior of objects built with these macros.
