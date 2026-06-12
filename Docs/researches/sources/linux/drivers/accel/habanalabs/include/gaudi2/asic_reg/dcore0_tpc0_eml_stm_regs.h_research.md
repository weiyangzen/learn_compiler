# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_stm_regs.h

## Purpose
Defines the system trace macrocell register map for TPC0 EML. The block contains DMA controls, hardware-event routing, stimulus-port controls, trigger or override state, and identification registers.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_EML_STM_*` family. Important structures include the DMA control set (`STMDMA*`), hardware-event registers (`STMHE*`), and stimulus-port or trigger registers (`STMSP*`, `STMITTRIGGER`). The header exports 54 address macros over the range `0x3C04`-`0x3FFC`; representative entries are `mmDCORE0_TPC0_EML_STM_STMDMASTARTR`, `mmDCORE0_TPC0_EML_STM_STMDMASTOPR`, `mmDCORE0_TPC0_EML_STM_STMDMASTATR`, `mmDCORE0_TPC0_EML_STM_STMDMACTLR`, `mmDCORE0_TPC0_EML_STM_STMDMAIDR`, `mmDCORE0_TPC0_EML_STM_STMHEER`.

## Control Flow
Software can enable event sources, configure export behavior, optionally stream trace through the DMA path, and use stimulus or trigger controls during debug sessions.

## Dependencies
Depends on tracing software that understands STM packet semantics and on any upstream producers routed into the macrocell.

## Integration Points
Integrates as a trace-generation endpoint within the TPC0 EML stack, complementing the funnel and ETF blocks.

## Risks
STM configuration can be invasive: enabling the wrong channels or overrides may distort output or consume bandwidth unexpectedly. DMA sequencing mistakes can also leave capture state inconsistent.

## Test/Build Signals
Build signal is limited. Runtime evidence would be valid STM output after representative event, DMA, and trigger state is configured.
