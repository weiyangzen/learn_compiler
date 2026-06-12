# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/ibuf_ctrl.c

## Purpose
Publishes per-IBUF controller process-count limits for ISP2401.

## Important APIs/Data Structures
Defines `N_IBUF_CTRL_PROCS` with limits 8, 4, and 4 for the three IBUF controller ids.

## Control Flow
No dynamic flow; this file initializes constant topology data.

## Dependencies
Depends on `type_support.h`, `system_global.h`, and `ibuf_ctrl_global.h`.

## Integration Points
Used by IBUF controller configuration and state code to bound per-process loops.

## Risks
Incorrect limits can cause unconfigured stream2mmio SIDs or invalid IBUF register access.

## Test/Build Signals
Build validates extern definition. Runtime signs are correct input buffering across controllers and no bounds assertions.
