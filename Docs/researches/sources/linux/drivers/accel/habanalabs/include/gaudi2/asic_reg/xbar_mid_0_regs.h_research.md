# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/xbar_mid_0_regs.h

## Purpose
This auto-generated header defines the register map for the `XBAR_MID_0` crossbar instance. It is structurally the same as `XBAR_EDGE_0`, but with a different base offset, indicating a separate crossbar position in Gaudi2’s internal interconnect fabric.

## Important APIs/data structures
The file exposes the same functional groups as the edge variant:
- LBW and debug base/mask windows for HIF, HMMU, EDMA, HBM, and peer XBAR targets.
- Internal address-routing knobs and EMEM bit-location controls.
- HIF/MMU arbitration and HBM response override registers.
- Twelve read and twelve write rate-limiter registers.
- End-to-end credit, upscale/down-conversion, and LFSR-related controls.

There are no functions, enums, or masks.

## Control flow
The file has no logic. Expected flow mirrors the edge crossbar:
1. Program route windows.
2. Set arbitration and mapping policy.
3. Configure per-channel rate limits and conversion behavior.
4. Inspect debug or credit registers during tuning.

## Dependencies
- Parallel to `xbar_edge_0_regs.h`; software can likely use shared helper code over both instances.
- Depends on Gaudi2 topology knowledge from surrounding driver code and constants in `gaudi2.h`.

## Integration points
- Interconnect bring-up code can populate this instance’s routing windows using the same algorithms used for other XBAR blocks.
- Debug/performance code can compare `MID` and `EDGE` instances to diagnose congestion or routing issues within a dcore.

## Risks
- Because the register naming is nearly identical to the edge instance, confusing the two headers or base addresses is easy.
- Nothing in the file describes which actual physical traffic should traverse this `MID` crossbar versus other XBAR instances; that must come from external topology logic.

## Test/build signals
- Build signal: clean preprocessing and compatibility with any shared XBAR programming helpers.
- Runtime signal: correct integration would show proper mid-fabric address routing and sensible performance under load.
