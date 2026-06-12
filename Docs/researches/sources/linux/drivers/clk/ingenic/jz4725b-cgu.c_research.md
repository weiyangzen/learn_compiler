# Research: sources/linux/drivers/clk/ingenic/jz4725b-cgu.c

## Purpose
This file describes the JZ4725B clock tree in the declarative Ingenic CGU format. It enumerates external inputs, the main PLL, core and memory dividers, peripheral clocks, simple gates, and a few special cases such as the RTC source mux and inverted UDC PHY gate bit.

## Important APIs and data structures
- `jz4725b_cgu_clocks[]` is the full SoC clock table keyed by `ingenic,jz4725b-cgu.h` binding IDs.
- Local divider tables `jz4725b_cgu_cpccr_div_table` and `jz4725b_cgu_pll_half_div_table` define non-linear register encodings.
- `pll_od_encoding[]` describes the sparse post-divider encoding for the PLL.
- `jz4725b_cgu_init()` constructs the shared `struct ingenic_cgu`, registers all clocks, and attaches the PM syscore helper.

## Control flow
- Early boot DT matching on `ingenic,jz4725b-cgu` invokes `jz4725b_cgu_init()`.
- The function hands the static table to `ingenic_cgu_new()` and `ingenic_cgu_register_clocks()`.
- After registration, `ingenic_cgu_register_syscore()` wires the shared low-power-mode suspend helper.
- Runtime behavior is otherwise table-driven by `cgu.c`.

## Dependencies
- Shared Ingenic CGU engine and PM helper.
- JZ4725B DT binding clock IDs.
- Common clock framework via `cgu.c`.

## Integration points
- Exports clocks through the shared onecell provider created by `cgu.c`.
- Compatible string: `ingenic,jz4725b-cgu`.
- Critical clocks are marked in the table for CPU (`cclk`) and DRAM (`mclk`) safety.

## Risks
- Comments already flag uncertainty for some parent choices such as `bch` and `tcu`, which means the table is partly based on best-effort interpretation rather than perfect documentation.
- The `ext/512` clock notes a documentation mismatch: hardware appears to divide by 256 even though the name suggests 512.
- The file depends entirely on the descriptor table being correct; there is no extra runtime validation beyond generic registration failures.

## Test/build signals
- Build signal is correct compilation against the binding header and `cgu.h` descriptors.
- Runtime signal is successful `CLK_OF_DECLARE_DRIVER` init and correct peripheral clock availability, especially for muxed clocks like I2S, SPI, and RTC.
- Suspend/resume behavior inherits coverage from the shared PM helper rather than local test code.
