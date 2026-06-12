# Research: sources/linux/arch/powerpc/sysdev/xics/ics-opal.c

## Purpose
Implements an OPAL-managed XICS source-controller backend, delegating source routing and masking to OPAL firmware calls.

## Important APIs/Data Structures
The main API is `ics_opal_init()`. Important helpers are `ics_opal_unmask_irq()`, `ics_opal_mask_irq()`, `ics_opal_set_affinity()`, `ics_opal_check()`, and `ics_opal_get_server()`. The runtime state is a single static `struct ics` instance `ics_hal`.

## Control Flow
Initialization requires `FW_FEATURE_OPAL`, patches the chip EOI to the active ICP backend, and registers the singleton `ics` with the common XICS layer. Runtime unmask computes the desired server from the IRQ affinity mask, mangles it into OPAL form, and calls `opal_set_xive()` with `DEFAULT_PRIORITY`. Masking sets the priority to `0xff` on the current default server. Affinity updates fetch the current XIVE state with `opal_get_xive()`, compute the target server, and write the updated routing back through OPAL.

## Dependencies
Depends on OPAL firmware APIs, the shared XICS IRQ-type/retrigger helpers, SMP affinity helpers, and firmware feature detection.

## Integration Points
This file is the source-controller counterpart to `icp-opal.c` and plugs into `xics-common.c` as the source-manager implementation on OPAL systems.

## Risks
All source operations depend on OPAL return codes and the server mangling convention used here. The backend is global rather than per-controller, so it assumes OPAL owns a unified source namespace.

## Test/Build Signals
There are no self-tests. Runtime signals are the `ICS OPAL backend registered` message and correct interrupt routing changes when affinities are adjusted.
