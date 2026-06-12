# Research: sources/linux/drivers/clk/renesas/renesas-cpg-mssr.h

## Purpose

This header defines the shared declarative interface for the generic Renesas CPG/MSSR driver. It describes how SoC-specific files express core clocks, module clocks, register-layout differences, critical resources, and optional callbacks consumed by `renesas-cpg-mssr.c`.

## Important APIs/Data Structures

- `struct cpg_core_clk` is the schema for core clock descriptions. It carries the clock name, exported ID, type, parent ID, fixed-factor parameters, register offsets, divider tables, mux parent names, configuration words, and per-type flags.
- `struct cpg_mssr_pub` is the narrow runtime object shared with SoC-specific custom registration callbacks. It exposes the mapped base pointers, raw notifier chain, RMW lock, and registered clock array.
- `enum clk_types` defines the generic clock kinds the common implementation understands directly: external input, fixed factor, DIV6 programmable, DIV6 read-only, and fixed rate.
- `struct mssr_mod_clk` is the compact description for module-stop clocks: name, final packed ID, and parent clock ID.
- `enum clk_reg_layout` abstracts the hardware register model differences among R-Car Gen2/Gen3, RZ/A standby-control, R-Car Gen4, and RZ/T2H.
- `struct cpg_mssr_info` is the master SoC description. It bundles early clocks, normal core clocks, module clocks, exported limits, critical clock lists, PM-eligible core clocks, register-layout selection, and optional callbacks for SoC-specific init or custom clock registration.

## Control Flow

- SoC files populate static `struct cpg_mssr_info` instances using the helper macros from this header such as `DEF_INPUT`, `DEF_FIXED`, `DEF_DIV6P1`, `DEF_RATE`, and `DEF_MOD`.
- During early boot or normal probe, `renesas-cpg-mssr.c` reads those tables, allocates clock array slots according to `num_total_core_clks` and `num_hw_mod_clks`, and walks the clock descriptions in order.
- If a `cpg_core_clk` entry uses one of the generic `enum clk_types`, the common code registers it directly. Otherwise, it calls the SoC-specific `cpg_clk_register()` callback declared in `struct cpg_mssr_info`.
- Module clocks are packed into the combined clock index space using `MOD_CLK_PACK()` or `MOD_CLK_PACK_10()`, so the header’s ID macros directly control runtime lookup, OF translation, and reset indexing.

## Dependencies

- Pulls in `<linux/notifier.h>` because the shared public structure exposes a raw notifier chain.
- Relies on CCF types such as `struct clk_div_table`, even though this header forward-declares only the pieces it needs directly.
- Depends on the common `MOD_CLK_BASE` numbering convention defined in Renesas clock DT bindings and surrounding clock framework headers.

## Integration Points

- SoC-specific clock description files include this header to build `*_cpg_mssr_info` tables exported to the generic driver.
- `cpg_mssr_early_init()` and `mssr_mod_nullify()` are declared here so SoC code can trigger early registration or prune unsupported module clocks at runtime.
- The many `extern const struct cpg_mssr_info ...` declarations connect this common schema to concrete SoC implementations selected through OF match data.
- The callback hooks in `struct cpg_mssr_info` are the extension points for custom clock registration and pre-probe SoC initialization.

## Risks

- The header mixes packed numbering conventions, register-layout selection, and callback contracts. If a SoC description misstates any of them, the common driver can still compile while misprogramming hardware.
- `struct cpg_core_clk` is intentionally overloaded across several clock types. Fields like `div`, `mult`, `offset`, `dtable`, and `parent_names` are meaningful only for some variants, so bad initializers can be subtle.
- The packed-module ID macros encode hardware numbering assumptions directly. Reusing the wrong macro family for a standby-control SoC versus a standard MSSR SoC will break both clock lookup and reset translation.

## Test/Build Signals

- Build signal: any SoC description using this header must satisfy the struct field expectations and macro initializers for the generic CPG/MSSR code to compile.
- Integration signal: a correct `cpg_mssr_info` should let `renesas-cpg-mssr.c` register all intended core and module clocks without unresolved parents or out-of-range IDs.
- OF signal: the `last_dt_core_clk`, `num_total_core_clks`, and packed module numbering must align with DT clock specifiers or consumers will see invalid index errors.
- Extension signal: custom clocks should only require `cpg_clk_register()` when they fall outside the generic `enum clk_types` handled directly by the common implementation.
