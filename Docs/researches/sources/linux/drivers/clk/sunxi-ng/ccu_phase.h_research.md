# Research: sources/linux/drivers/clk/sunxi-ng/ccu_phase.h

## Purpose
This header defines the SUNXI CCU phase clock metadata and macro constructor for clocks exposing a programmable phase/delay field.

## Important APIs/Data Structures
- `struct ccu_phase` stores the delay field shift/width and `struct ccu_common`.
- `SUNXI_CCU_PHASE(...)` constructs a phase clock bound to `ccu_phase_ops`.
- `hw_to_ccu_phase()` downcasts from `clk_hw`.
- Declares exported `ccu_phase_ops`.

## Control Flow
- No runtime flow here.
- Macro initialization determines which register field `ccu_phase.c` interprets as the phase delay.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`.

## Integration Points
- Included by SoC-specific modern CCU files that need phase-adjustable outputs.

## Risks
- The header does not encode any hardware-specific degree mapping rules; those are implicit in `ccu_phase.c` and the surrounding clock topology.

## Test/Build Signals
- Build signal is successful macro expansion and linkage.
- Runtime signal is indirect through `ccu_phase_ops`.
