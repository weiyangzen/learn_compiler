# Research: sources/linux/drivers/clk/mvebu/common.c

## Purpose
- Provides the shared implementation for MVEBU root/core clocks, optional SSCG correction, and gate-clock registration with suspend/resume preservation.

## Important APIs/Data Structures
- `kirkwood_fix_sscg_deviation()` reads the `sscg` node and adjusts the CPU clock according to spread-spectrum settings.
- `mvebu_coreclk_setup()` allocates a onecell provider and registers TCLK, CPUCLK, derived fixed-factor clocks, and optional REFCLK from a `coreclk_soc_desc`.
- `struct clk_gating_ctrl` stores the gate provider’s state, backing register, and suspend snapshot.

## Control Flow
- `mvebu_coreclk_setup()` maps the SAR register block, queries the SoC-specific callbacks for each rate/ratio, registers clocks, unmaps SAR, and installs the provider.
- `mvebu_clk_gating_setup()` maps the gating register block, counts descriptors, registers one `clk_gate` per descriptor, adds a custom OF provider that looks up clocks by gate bit, and registers syscore suspend/resume hooks.
- Suspend saves the raw gate register and resume rewrites it verbatim.

## Dependencies
- Uses OF helpers, common clock provider APIs, syscore suspend/resume infrastructure, and the contracts declared in `common.h`.

## Integration Points
- All Armada/Dove/Kirkwood/Orion family root/gating files delegate their actual registration to this implementation.

## Risks
- The gating provider is singleton-global via static `ctrl`; the implementation explicitly forbids more than one instantiated gateable clock device.
- `kirkwood_fix_sscg_deviation()` depends on a globally named `sscg` node rather than an explicit phandle, which is brittle.

## Test/Build Signals
- Build signal: central helper object for most MVEBU SoCs.
- Runtime signal: logs singleton violations, missing SSCG resources, and relies on `WARN_ON()` for allocation/register failures.
