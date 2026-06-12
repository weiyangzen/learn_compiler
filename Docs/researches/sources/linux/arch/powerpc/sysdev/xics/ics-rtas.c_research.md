# Research: sources/linux/arch/powerpc/sysdev/xics/ics-rtas.c

## Purpose
Implements an RTAS-backed XICS source-controller backend for IBM firmware environments where interrupt source control is provided by RTAS services.

## Important APIs/Data Structures
The primary API is `ics_rtas_init()`. Important helpers are `ics_rtas_unmask_irq()`, `ics_rtas_mask_irq()`, `ics_rtas_set_affinity()`, `ics_rtas_check()`, and `ics_rtas_get_server()`. Runtime state is the singleton `struct ics` `ics_rtas` plus the cached RTAS service tokens.

## Control Flow
`ics_rtas_init()` resolves RTAS function tokens for get/set-XIVE and int on/off, patches the chip EOI callback, and registers the singleton backend if the required services exist. Runtime unmask calls `ibm,set-xive` to select the target server and default priority, then `ibm,int-on` to enable delivery. Masking calls `ibm,int-off` followed by `ibm,set-xive(..., 0xff)` to detach the slot. Affinity updates query current XIVE state with `ibm,get-xive`, choose a new server through `xics_get_irq_server()`, and reapply the existing priority on that server.

## Dependencies
Depends on RTAS service dispatch, the shared XICS infrastructure, SMP affinity helpers, and OF matching policy for host nodes.

## Integration Points
This backend is the source-controller implementation used by `xics-common.c` on firmware-managed IBM systems lacking OPAL/native ICS support.

## Risks
The backend hinges on RTAS token availability and correct firmware behavior. Its host-match rule is intentionally broad, matching almost everything except `chrp,iic`, so a malformed interrupt parent could be claimed unexpectedly.

## Test/Build Signals
There are no self-tests. Runtime signals are successful token discovery and functioning RTAS-based masking, unmasking, and affinity changes.
