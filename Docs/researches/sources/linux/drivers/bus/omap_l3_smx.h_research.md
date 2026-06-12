# Research: sources/linux/drivers/bus/omap_l3_smx.h

## Purpose

This header defines the register map, status-bit layout, decode enums, runtime structure, and static source-to-agent offset tables used by the OMAP3 L3 SMX interconnect error handler.

## Important APIs/Data Structures

- Register offsets such as `L3_AGENT_STATUS`, `L3_ERROR_LOG`, `L3_ERROR_LOG_ADDR`, `L3_SI_FLAG_STATUS_0`, and `L3_SI_FLAG_STATUS_1` define the MMIO contract for the runtime driver.
- Status masks like `L3_STATUS_0_TIMEOUT_MASK`, `L3_AGENT_STATUS_CLEAR_IA`, and `L3_AGENT_STATUS_CLEAR_TA` control severity decisions and log clearing.
- `enum omap3_l3_initiator_id` and `enum omap3_l3_code` provide the symbolic IDs decoded by `omap_l3_smx.c`.
- `struct omap3_l3` carries the runtime device pointer, mapped register base, IRQ numbers, and a small inband-error flag.
- `omap3_l3_app_bases[]`, `omap3_l3_dbg_bases[]`, and `omap3_l3_bases[]` map sideband status-bit positions to the corresponding agent register block offsets.

## Control Flow

- The header itself is declarative, but it drives the runtime handler’s full decode path.
- `omap3_l3_app_irq()` reads either `L3_SI_FLAG_STATUS_0` or `_1`, finds the first asserted bit, and uses `omap3_l3_bases[int_type][err_source]` to locate the agent block to inspect.
- Decode helpers in the `.c` file use the bit positions and enums defined here to interpret the error log.
- Clearing logic also depends on the status-clear constants from this header.

## Dependencies

- Kernel type definitions and helper macros for `u64`, `BIT`, and structure declarations.
- Tight coupling with `omap_l3_smx.c`, which is the only direct consumer of the tables and enums.

## Integration Points

- Platform resources and IRQ wiring feed the runtime driver, but this header determines how those raw status bits get mapped back to logical initiators and blocks.
- Diagnostic output quality depends on the correctness of the enums and static offset arrays defined here.

## Risks

- The static offset tables are large, sparse, and partially reserved, so data-entry mistakes can redirect fault decoding to the wrong agent block.
- Timeout severity depends on `L3_STATUS_0_TIMEOUT_MASK`; if that mask drifts from hardware reality, the runtime driver may either underreact or crash too aggressively.
- Because the data is embedded in a header, any reuse outside the intended driver would duplicate rather than centralize maintenance.

## Test/Build Signals

- Build signal: the header must satisfy all symbol, enum, and array references in `omap_l3_smx.c`.
- Runtime signal: correct initiator names and valid agent addresses during fault decoding effectively validate these definitions.
- Regression signal: nonsensical source-to-block routing or impossible initiator IDs usually points back to stale table content here.
