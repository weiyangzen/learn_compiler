# Research: sources/linux/drivers/clk/spear/clk.h

## Purpose
This header defines the common data structures, register masks, and constructor prototypes shared by the SPEAr clock helper drivers. It is the interface contract tying the helper implementations and the SoC topology files together.

## Important APIs/Data Structures
It defines `struct aux_clk_masks`, `struct aux_rate_tbl`, `struct frac_rate_tbl`, `struct gpt_rate_tbl`, `struct pll_rate_tbl`, and the runtime objects `struct clk_aux`, `struct clk_frac`, `struct clk_gpt`, `struct clk_vco`, and `struct clk_pll`. It also declares the registration helpers `clk_register_aux()`, `clk_register_frac()`, `clk_register_gpt()`, `clk_register_vco_pll()`, and the generic rounding helper `clk_round_rate_index()`.

## Control Flow
The header itself is declarative, but it strongly shapes runtime control flow by defining what metadata each helper implementation must populate: register base pointers, rate tables, lock pointers, and parent naming conventions. The function prototypes here are the only public entry points used by the SoC initialization files in this subset.

## Dependencies
The file depends on Linux clock-provider types, spinlock types, and basic integer types. All SPEAr helper `.c` files in this directory include it directly.

## Integration Points
The topology files for SPEAr1310 and SPEAr1340 fill these structures with SoC-specific masks and rate tables, then call the constructor APIs declared here. Because the runtime objects hold raw `void __iomem *` register pointers and optional spinlocks, this header is also the handoff point between platform mapping code and helper logic.

## Risks
The interface exposes raw register addresses and mutable rate-table pointers, so lifetime and correctness are entirely the caller's responsibility. Constructor callers must also understand each helper's error-return conventions because the prototypes do not encode the mixed `ERR_PTR`/`NULL` behavior used in some implementations.

## Test/Build Signals
This header's main signals are compile-time: helper implementations and SoC files must agree on structure layout and constructor signatures. Runtime validation appears indirectly through successful helper registration and correct operation of clocks instantiated from these types.
