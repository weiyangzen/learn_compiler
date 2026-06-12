# Research: sources/linux/net/atm/protocols.h

## Purpose
`protocols.h` declares raw ATM AAL transport initialization entry points used by the common VCC connect path. It separates AAL-specific callback setup from generic VCC connection code.

## Important APIs/Data Structures
The declared APIs are `atm_init_aal0`, `atm_init_aal34`, and `atm_init_aal5`. Each takes a `struct atm_vcc *` and installs VCC push, pop, OAM, and send callbacks appropriate for the selected ATM Adaptation Layer.

## Control Flow
There is no executable control flow in the header. `common.c` selects one of these functions in `__vcc_connect` based on `vcc->qos.aal` after VPI/VCI assignment and before traffic parameter adjustment and device `open`.

## Dependencies
The header depends on `struct atm_vcc` being visible to including C files through ATM device headers. The implementations live in `raw.c`.

## Integration Points
`common.c` includes this header for AAL setup. `raw.c` implements the functions. External modules can rely on exported `atm_init_aal5`, while AAL0/AAL34 are used internally by the ATM core in this subset.

## Risks
Prototype changes affect the VCC connect path directly. Because AAL setup installs function pointers used later by send/receive callbacks, mismatches can compile but produce runtime failures if implementations drift from expected VCC semantics.

## Test/Build Signals
Build signals are clean compile and link between `common.c` and `raw.c`. Runtime coverage should connect VCCs with AAL0, AAL3/4, default AAL5, and explicit AAL5 to verify callback initialization and stats selection.
