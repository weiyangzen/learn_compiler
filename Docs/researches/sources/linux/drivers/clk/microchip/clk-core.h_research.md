# Research: sources/linux/drivers/clk/microchip/clk-core.h

## Purpose
This header defines the shared descriptor types and registration prototypes used by PIC32 clock drivers. It is the public internal contract between `clk-core.c` and SoC-specific assembly files such as `clk-pic32mzda.c`.

## Important APIs/Data Structures
`struct pic32_clk_common` carries the device pointer, MMIO base, and spinlock shared by all registered PIC32 clocks. The descriptor structs `pic32_sys_pll_data`, `pic32_sys_clk_data`, `pic32_ref_osc_data`, `pic32_periph_clk_data`, and `pic32_sec_osc_data` encode everything the factory functions need to instantiate a concrete `clk_hw`. The header also declares all exported ops tables and registration helpers.

## Control Flow
There is no executable logic here. Control flow is established when a board driver fills one of the descriptor structs, passes it with a `pic32_clk_common` to a registration helper, and `clk-core.c` materializes the runtime clock object from that description.

## Dependencies
The header depends on `linux/clk-provider.h` for the clock framework types. It is intentionally light on includes so SoC-specific sources can build descriptor tables without pulling in the implementation.

## Integration Points
`clk-pic32mzda.c` and any other PIC32 clock provider sources include this header to define their static descriptor tables and call the registration helpers. The symbols declared here must stay synchronized with `clk-core.c`.

## Risks
Because the file encodes register offsets and masks as plain integers in descriptors, there is little compile-time protection against mixing the wrong descriptor type with the wrong registration function. API drift between the header and implementation would also break multiple SoC drivers at once.

## Test/Build Signals
Build-time validation is strong here: mismatched prototypes or missing fields would fail compilation quickly. Runtime correctness depends on consumers populating the descriptor structs with valid register addresses, parent names, and masks before calling the helpers.
