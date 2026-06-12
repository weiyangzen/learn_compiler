# Research: sources/linux/net/dsa/devlink.h

## Purpose
This header declares internal DSA devlink lifecycle helpers.

## Important APIs and Data Structures
It forward-declares `struct dsa_port` and `struct dsa_switch`, then declares devlink setup/teardown for ports and allocation/registration/freeing for switches.

## Control Flow
No executable control flow is present. The declarations define the call surface used by `dsa.c` to sequence devlink around switch and port setup.

## Dependencies
The header depends on DSA object types from `<net/dsa.h>` in implementation consumers.

## Integration Points
`dsa.c` calls these helpers when setting up ports and switches. `devlink.c` owns the implementations and the actual interaction with the devlink subsystem.

## Risks
The setup ordering encoded by callers is important: switch devlink allocation must happen before driver setup, while registration happens after setup. Signature changes must preserve that lifecycle.

## Test and Build Signals
Successful DSA core compilation verifies the declarations. Runtime signals are visible through devlink device/port creation and cleanup.
