# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_eml_busmon_0_regs.h

## Purpose
Defines the Embedded Monitor Logic bus-monitor register map for TPC0. The register names show a programmable monitor with control/reset/interrupt state, trigger thresholds, multiple start/end address windows, and standard identification registers.

## Important APIs/Data Structures
The API is the `mmDCORE0_TPC0_EML_BUSMON_0_*` address family. Key substructures are the control block (`CR`, `REG_RESET`, `INT_CLR`, `TRIG_TH`) and the repeated address-window descriptors built from `ADDRL_S*`, `ADDRH_S*`, `ADDRL_E*`, and `ADDRH_E*` pairs. The header exports 70 address macros over the range `0x7000`-`0x7FFC`; representative entries are `mmDCORE0_TPC0_EML_BUSMON_0_CR`, `mmDCORE0_TPC0_EML_BUSMON_0_REG_RESET`, `mmDCORE0_TPC0_EML_BUSMON_0_INT_CLR`, `mmDCORE0_TPC0_EML_BUSMON_0_TRIG_TH`, `mmDCORE0_TPC0_EML_BUSMON_0_ADDRL_S0`, `mmDCORE0_TPC0_EML_BUSMON_0_ADDRH_S0`.

## Control Flow
Typical use is to configure one or more watch windows, arm the monitor, observe interrupts or status changes, and then clear or reset the block after capture.

## Dependencies
Depends on EML/debug infrastructure and on software that knows which traffic regions are worth monitoring. The ID registers imply a conventional ARM-style debug component layout.

## Integration Points
Integrates with runtime instrumentation and fault analysis around TPC0 traffic rather than with the normal compute fast path.

## Risks
Swapped start/end or low/high address programming can silently watch the wrong region or no region at all. Leaving the monitor enabled can also perturb timing during production flows.

## Test/Build Signals
Build signal is light; runtime signal comes from expected triggers, interrupts, and monitor state transitions after the watch windows are programmed.
