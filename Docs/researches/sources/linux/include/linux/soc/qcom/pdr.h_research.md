# Research: sources/linux/include/linux/soc/qcom/pdr.h

## Purpose
Defines Qualcomm Process Domain Restart helper interfaces built on top of QMI service registry state.

## Important APIs/Data Structures
`SERVREG_NAME_LENGTH` and `SERVREG_PFR_LENGTH` size service strings. `enum servreg_service_state` defines locator error, down, up, early-down, and uninitialized states. Opaque PDR handle/service structs are managed by allocation, lookup, restart, and release APIs.

## Control Flow
A client allocates a PDR handle with a status callback, registers service-name/path lookups, receives state-change callbacks, can request restart for a process domain, and releases the handle at teardown.

## Dependencies
Depends on QMI helpers and Qualcomm service-registry protocols.

## Integration Points
Remote-service clients track modem/DSP process domains and react to restart or availability events through this API.

## Risks
Callback strings and private data must remain valid for registration lifetime. Restart requests affect remote processors and can disrupt other clients.

## Test/Build Signals
Build signals are PDR users compiling with QMI support. Runtime signals include service up/down callbacks, early-down handling, restart request behavior, and clean release.
