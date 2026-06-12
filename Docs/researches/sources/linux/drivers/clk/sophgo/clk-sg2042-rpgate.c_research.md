# Research: sources/linux/drivers/clk/sophgo/clk-sg2042-rpgate.c

## Purpose
Implements the SG2042 RP subsystem gate-clock provider for RXU and MP processor-domain clocks.

## Important APIs/Data Structures
- `struct sg2042_rpgate_clock` stores the exported clock ID, gate-register offset, and bit index.
- `sg2042_clk_register_rpgates()` registers simple gate clocks using `devm_clk_hw_register_gate_parent_data()`.
- `sg2042_init_clkdata()` and `sg2042_rpgate_probe()` perform provider allocation and registration.
- Static table `sg2042_gate_rp[]` enumerates all RXU and MP gates.

## Control Flow
The file is mostly a static gate table. Probe allocates provider storage, maps the RP gate register window, registers every gate clock against its firmware parent `rpgate`, stores the returned `clk_hw` in the onecell array, and then publishes the provider. The MP gates are marked critical, while the RXU gates are regular controllable branches.

## Dependencies
- DT binding IDs from `sophgo,sg2042-rpgate.h`.
- Shared provider container from `clk-sg2042.h`.
- Requires the parent clock named `rpgate`, which is produced by the SG2042 clock-generator driver according to Kconfig help text.

## Integration Points
- Binds to `compatible = "sophgo,sg2042-rpgate"`.
- Acts as the last stage in the SG2042 clock-provider chain, exporting RP-domain gates to processor-related consumers.

## Risks
- The provider depends on the parent `rpgate` existing and being named consistently; if CLKGEN is absent or renamed, registration still compiles but runtime parent resolution fails.
- Only gate control is modeled; status/control register pairs for MPs are present as offsets but not used for richer handshaking.

## Test/Build Signals
- Build signal: separate platform driver enabled by `CONFIG_CLK_SOPHGO_SG2042_RPGATE`.
- Runtime signal: registration failure logs the affected gate name.
- No standalone tests are included.
