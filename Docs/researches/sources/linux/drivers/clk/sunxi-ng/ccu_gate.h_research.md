# Research: sources/linux/drivers/clk/sunxi-ng/ccu_gate.h

## Purpose
This header defines the simple gate clock class for SUNXI CCU and the macro constructors used throughout the SoC-specific descriptions.

## Important APIs/Data Structures
- `struct ccu_gate` combines an enable bit with `struct ccu_common`.
- Macro families include `SUNXI_CCU_GATE`, `SUNXI_CCU_GATE_HW`, `SUNXI_CCU_GATE_FW`, `SUNXI_CCU_GATE_HWS`, and parent-data variants with optional fixed predivision.
- `hw_to_ccu_gate()` downcasts from `clk_hw`.
- Declares low-level gate helper functions and exported `ccu_gate_ops`.

## Control Flow
- Macro choice determines how parent relationships are encoded: by string, firmware name, `clk_hw`, or parent-data records.
- Predivider variants set `CCU_FEATURE_ALL_PREDIV` and store a fixed divider in `common.prediv`.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`.

## Integration Points
- Included by most SoC-specific CCU implementation files and by other helper modules that need gate behavior.
- Provides the declaration layer consumed by `ccu_gate.c`.

## Risks
- Parent declaration style must match the surrounding subsystem expectations, or provider registration will succeed but parent lookup may fail.
- Fixed-prediv gate macros hide rate shaping inside what otherwise looks like a pure gate.

## Test/Build Signals
- Build signal is successful macro expansion and linking against `ccu_gate_ops`.
- Runtime signal is correct provider registration and gate behavior for instantiated clocks.
