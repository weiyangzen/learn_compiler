# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_rtr_regs.h

## Purpose
- Auto-generated register map for `TPC6_RTR`, the router/fabric control block around TPC6.
- Encodes arbitration, split-policy, range-steering, regulator, and scrambling controls for block-local traffic.

## Important APIs/Data Structures
- Exports 150 `#define mmTPC6_RTR_*` constants.
- High-bandwidth and low-bandwidth flows each expose directional arbitration for read request/response and write request/response traffic.
- Debug traffic has a dedicated arbitration bank.
- Split control uses coefficient arrays, split configuration, saturation/token reset, and timeout registers.
- Range steering uses HBW low/high mask/base arrays and LBW mask/base arrays.
- Additional controls include regulator state/result registers and scrambling options.

## Control Flow
- No procedural code exists in this header.
- The register surface suggests software configures fairness and routing policy first, then uses hit/result/debug registers to observe how traffic is classified.
- Independent request/response knobs show the hardware can be tuned per path, not just globally.

## Dependencies
- Compile-time dependency is only the preprocessor.
- Runtime consumers need knowledge of field encodings and safe fabric-programming points.
- The block’s operational meaning depends on the broader Goya memory topology, but this header carries only addresses.

## Integration Points
- Integrates with TPC6 memory routing between local compute resources and wider device interconnects.
- When TPC6 async events signal decode, queue, or kernel issues in `goya_async_events.h`, this router is a likely diagnostic companion.
- Range-table programming necessarily cooperates with system address assignments such as host/SRAM/DRAM regions described in `goya.h`.

## Risks
- Incorrect arbitration and range-table programming can cause severe performance regressions or misrouted accesses.
- Debug and scrambling controls are low-level knobs whose misuse may complicate debugging rather than help it.
- The generated symbol set includes unusual spellings; wrappers should not attempt to rename or "fix" them.
- Because bitfields are absent, even correct address usage can still yield wrong behavior if field values are sourced incorrectly.

## Test/Build Signals
- Build success confirms only symbol presence.
- Effective validation requires multi-path traffic on hardware and observation of routing/range-hit behavior.
- Regressions are more likely to present as stalls or routing faults under load than as compile failures.
