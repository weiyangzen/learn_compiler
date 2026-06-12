# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd_mon.h

## Purpose
Declares common monitor APIs for CXD2880 tuner-demodulator state that are not specific to DVB-T or DVB-T2.

## Important APIs/Data Structures
Declares RF-level monitors for main and sub branches and internal CPU status monitors for main and sub branches. All functions operate on `struct cxd2880_tnrdmd` and write integer or `u16` outputs.

## Control Flow
The header has no implementation. Callers use RF-level monitors after active tuning and CPU-status monitors during initialization or diagnostics.

## Dependencies
Includes common helpers and the tuner-demod core header.

## Integration Points
`cxd2880_integ.c` uses CPU status polling. DVB-T and DVB-T2 SSI calculations use RF level. Diversity paths use the sub variants.

## Risks
Sub variants require a main diversity object. RF-level results may depend on optional compensation callbacks configured in the tuner-demod object.

## Test/Build Signals
Compile coverage verifies declarations. Runtime signals are successful init polling and plausible RF readings used by SSI calculations.
