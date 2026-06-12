# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_tnrdmd.h

## Purpose
Primary internal control interface for the CXD2880 tuner-demodulator core.

## Important APIs/Data Structures
Defines chip IDs, valid-chip macro, device states, diversity modes, clock modes, TS output interfaces, crystal sharing, spectrum sense, configuration IDs, lock result values, GPIO modes, serial TS clock modes, PID filter config, LNA threshold tables, create parameters, diversity create parameters, and `struct cxd2880_tnrdmd`.

## Control Flow
The header declares the lifecycle and control sequence: create, initialize in two phases, perform common tuning phases, enter sleep, configure persistent options, operate GPIO/interrupt/TS controls, and freeze/unfreeze demod registers for coherent monitor reads.

## Dependencies
Includes atomic support, common helpers, register I/O, generic DTV definitions, and DVB-T/DVB-T2 metadata headers.

## Integration Points
All CXD2880 modulation-specific control and monitor code depends on this header. It is also the integration target for SPI register I/O and the higher frontend wrapper.

## Risks
`struct cxd2880_tnrdmd` carries mutable hardware state and branch links; misuse can break diversity operation or tune lifecycle. Configuration IDs encode register behavior and valid state constraints.

## Test/Build Signals
Compile all CXD2880 objects to verify the shared interface. Runtime signals include valid chip detection, correct state transitions, and successful configuration persistence across sleep/tune cycles.
