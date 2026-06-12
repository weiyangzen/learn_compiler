# Research: sources/linux/drivers/clk/nxp/clk-lpc18xx-ccu.c

## Purpose
Registers LPC18xx/LPC43xx CCU branch clocks, where each branch is a gate and sometimes a fixed divide-by-two stage rooted at one of the base clocks exported by the CGU.

## Important APIs/Data Structures
- `struct lpc18xx_clk_branch` describes each branch register: base clock name, branch name, offset, flags, and the embedded `clk_gate`.
- `clk_branches[]` is the authoritative inventory of APB, CPU, peripheral, USB, SPI, SDIO, and audio branch clocks.
- `lpc18xx_ccu_gate_endisable()` implements the hardware-specific enable and safe-disable write sequence, preserving the write-only divider field.
- `lpc18xx_ccu_register_branch_gate_div()` builds each branch as a composite of optional read-only divider plus gate.
- `lpc18xx_ccu_branch_clk_get()` is the OF provider lookup that matches an offset argument and the provider's `clock-names`.

## Control Flow
`lpc18xx_ccu_init()` maps the register block, reads the provider node's `clock-names`, and for each base clock name registers all associated branches. The provider lookup then resolves phandle arguments by branch offset and chosen base name. Some essential CPU/SDRAM branches are prepared immediately after registration.

## Dependencies
Depends on the CGU-exported base clock names, OF address mapping, the common clock composite helpers, and DT bindings where consumers pass branch offsets.

## Integration Points
Sits downstream of the CGU base clocks and upstream of most peripheral drivers on LPC18xx/LPC43xx. The OF provider only returns branches rooted in the base clocks named by the specific CCU DT node.

## Risks
The hardware requires a two-write disable sequence and inaccessible registers if the parent base clock is off; both behaviors are encoded manually here. A mismatch between DT `clock-names` and `clk_branches[].base_name` silently hides subsets of branches from consumers.

## Test/Build Signals
Build coverage is `CONFIG_ARCH_LPC18XX`. Runtime validation should include branch enable/disable on representative APB and CPU clocks, correct phandle resolution by offset, and boot stability with the essential pre-enabled branches.
