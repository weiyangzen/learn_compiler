# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-dummy-fe.h

## Purpose
This header exposes the dummy DDBridge DVB-C frontend attach function to core driver code.

## Important APIs/Data Structures
It declares `struct dvb_frontend *ddbridge_dummy_fe_qam_attach(void);` and includes Linux/DVB frontend headers needed for the return type.

## Control Flow
There is no runtime control flow in the header. It provides a guarded declaration used by C files that attach the dummy frontend.

## Dependencies
The header depends on `<linux/dvb/frontend.h>` and `<media/dvb_frontend.h>`.

## Integration Points
`ddbridge-core.c` includes this header and calls the attach function when a port type is `DDB_TUNER_DUMMY`.

## Risks
The guard and declaration are simple. The main risk is interface drift if the implementation changes the attach signature but this header is not updated.

## Test/Build Signals
Compiler checking of include users verifies the function prototype. Link-time resolution requires `ddbridge-dummy-fe.c` to be part of the build when the symbol is referenced.
