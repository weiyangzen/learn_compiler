# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_rtr_regs.h

## Purpose
- Auto-generated register map for `TPC4_RTR`, the router/fabric block surrounding TPC4.
- Exposes programmable arbitration, traffic splitting, address-range steering, and fabric debug controls.

## Important APIs/Data Structures
- The exported surface is 150 `#define mmTPC4_RTR_*` constants.
- `HBW_*` and `LBW_*` families each cover per-direction arbitration for read request/response and write request/response traffic.
- `DBG_*` registers provide a third arbitration plane for debug flows.
- `SPLIT_COEF_*`, `SPLIT_CFG`, saturation, reset-token, and timeout registers expose programmable traffic shaping.
- `HBW_RANGE_MASK_*`/`BASE_*` and `LBW_RANGE_MASK_*`/`BASE_*` arrays define address-hit routing tables.
- `RGLTR`, `RGLTR_WR_RESULT`, `RGLTR_RD_RESULT`, `SCRAMB_EN`, and `NON_LIN_SCRAMB` provide additional fabric/regulation controls.

## Control Flow
- There is no C logic, but the hardware-oriented flow is visible.
- Software can set arbitration weights, program split behavior, install address ranges, then read range-hit or regulator-result state to confirm routing outcomes.
- The separation of request and response directions implies tuning can target bottlenecks in one half of the path without changing the other.

## Dependencies
- Compile-time dependency is limited to macro expansion.
- Runtime use depends on code that understands safe reconfiguration points and register field encodings.
- This block sits beside queue/config blocks for the same TPC instance, but that relationship is inferred from naming rather than encoded directly here.

## Integration Points
- Integrates with TPC4 memory traffic management across high-bandwidth, low-bandwidth, and debug paths.
- The router is a natural diagnostic companion when TPC4 compute, queue, or decode events from `goya_async_events.h` indicate stalls or access faults.
- Address-range arrays suggest coordination with device memory-map knowledge from higher-level Goya configuration, including host/SRAM/DDR placement.

## Risks
- Arbitration values and range masks are low-level performance and correctness controls; invalid combinations can cause starvation or incorrect path selection.
- Scrambler and regulator registers are particularly risky because they change fabric behavior globally for the block rather than one request.
- Because the file publishes only addresses, maintainers can easily overfit assumptions from names that are not enforced by code.
- Auto-generated naming quirks such as `WPLIT_WR_TST_TOLEN` mean wrapper code must not normalize names by hand.

## Test/Build Signals
- Successful compile confirms the register names exist.
- Real validation requires hardware traffic generation across multiple directions and bandwidth classes, plus checking timeout/range-hit behavior.
- Behavioral regressions would usually show up as throughput collapse, routing faults, or async fabric errors rather than build failures.
