# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/psoc_timestamp_regs.h

## Purpose
This auto-generated header defines the MMIO offsets for the `PSOC_TIMESTAMP` block, which appears to expose an ARM-style system counter/timestamp peripheral inside the Gaudi2 platform SoC area.

## Important APIs/data structures
The interface is a small set of register-address macros:
- Control/status: `mmPSOC_TIMESTAMP_CNTCR`, `mmPSOC_TIMESTAMP_CNTSR`.
- Counter value: `mmPSOC_TIMESTAMP_CNTCVL`, `mmPSOC_TIMESTAMP_CNTCVU`.
- Frequency ID: `mmPSOC_TIMESTAMP_CNTFID0`.
- Peripheral/component identification: `PIDR0..7` and `CIDR0..3`.

No functions or structs are defined.

## Control flow
The file has no executable logic. The likely usage pattern, inferred from standard counter naming, is:
1. Read `CNTCR`/`CNTSR` to determine enable or running state.
2. Read `CNTCVL` and `CNTCVU` to obtain a 64-bit timestamp value.
3. Read `CNTFID0` if software needs the counter frequency for time conversion.
4. Optionally inspect `PIDR*` and `CIDR*` during low-level bring-up or diagnostics to verify the peripheral identity.

## Dependencies
- Depends on Gaudi2 MMIO access helpers outside this file.
- Depends on surrounding driver code to provide counter read ordering if a stable 64-bit read is required.
- Uses the common auto-generated register-header style shared with the rest of the ASIC register tree.

## Integration points
- Timestamp or profiling code can use these offsets to sample a platform-global timebase.
- Debug and bring-up code can verify the block through `PIDR`/`CIDR`.
- Any subsystem needing synchronization against PSOC time rather than engine-local counters would likely route through this block.

## Risks
- The file does not specify whether `CNTCVU` must be sampled before or after `CNTCVL` for rollover-safe reads.
- No reset state or access-width guarantees are included.
- Identity registers are present, but there is no inline explanation of expected values.

## Test/build signals
- Build signal: header-only macro file with a small, self-consistent register set.
- Runtime signal: a functioning integration should observe a monotonic counter and stable ID registers.
