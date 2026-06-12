# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_funnel_regs.h

## Purpose
Defines the EML trace funnel block for TPC0. The register names show a standard funnel with enable and priority control, integration-test state, claim/lock management, authentication status, and component identification.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_EML_FUNNEL_*` address set. The meaningful structure is the funnel control state composed of source-enable bits, arbitration priority, and lock/auth metadata. The header exports 26 address macros over the range `0x6000`-`0x6FFC`; representative entries are `mmDCORE0_TPC0_EML_FUNNEL_CTRL_REG`, `mmDCORE0_TPC0_EML_FUNNEL_PRIORITY_CTRL_REG`, `mmDCORE0_TPC0_EML_FUNNEL_ITATBDATA0`, `mmDCORE0_TPC0_EML_FUNNEL_ITATBCTR2`, `mmDCORE0_TPC0_EML_FUNNEL_ITATBCTR1`, `mmDCORE0_TPC0_EML_FUNNEL_ITATBCTR0`.

## Control Flow
Software configures which trace sources are admitted, optionally assigns priorities, and may use claim or lock registers during debug ownership flows before trace is routed onward.

## Dependencies
Depends on trace routing code and on peer EML producers and consumers such as the STM and ETF blocks.

## Integration Points
Integrates as the multiplexer that combines TPC0 trace sources before export into shared capture infrastructure.

## Risks
Misconfigured funnel selection or priority can hide the signal from one producer behind another, making downstream debug data incomplete or misleading.

## Test/Build Signals
Build signal is preprocessor-only. Runtime signal is successful trace routing after funnel control registers are configured.
