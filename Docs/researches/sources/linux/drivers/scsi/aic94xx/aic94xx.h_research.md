# Research: sources/linux/drivers/scsi/aic94xx/aic94xx.h

## Purpose
This is the top-level public header for the aic94xx driver. It centralizes driver identity strings, debug-printing macros, SCB timeout policy, global cache declarations, and cross-module function prototypes for libsas, task management, device management, and PHY control.

## Important APIs/data structures
Key macros are `ASD_DRIVER_NAME`, `ASD_DRIVER_DESCRIPTION`, `asd_printk()`, optional `ENTER`/`EXIT`, `ASD_DPRINTK`, and `AIC94XX_SCB_TIMEOUT`. The header forward-declares `struct asd_ha_struct` and `struct asd_ascb`, declares global slab caches `asd_dma_token_cache` and `asd_ascb_cache`, and exposes functions such as `asd_read_ocm()`, `asd_read_flash()`, `asd_dev_found()`, `asd_dev_gone()`, `asd_execute_task()`, `asd_set_dmamode()`, TMF callbacks, clear-nexus operations, and `asd_control_phy()`.

## Control flow
There is no runtime control flow in this header, but macro expansion controls logging. With `ASD_ENTER_EXIT`, `ENTER` and `EXIT` emit function-entry messages; otherwise they compile away. With `ASD_DEBUG`, `ASD_DPRINTK` prints through `asd_printk`; otherwise it compiles to `no_printk()`.

## Dependencies
The header includes Linux slab and ctype headers plus `<scsi/libsas.h>`. It assumes the rest of the aic94xx driver uses libsas domain-device, task, port, and PHY types as its external interface.

## Integration points
Every local aic94xx implementation file includes this header directly or indirectly for logging, shared prototypes, and cache globals. `aic94xx_init.c` defines the global caches and installs the libsas function template that points at the prototypes declared here. Task, TMF, DDB, and HWI modules provide the implementations.

## Risks
Because this header is widely included, changes to debug macros or public prototypes have broad compile impact. `AIC94XX_SCB_TIMEOUT` is used as default command timeout for internally managed SCBs, so changing it affects error-recovery latency. The global cache externs require exactly one definition and orderly initialization before allocation helpers are used.

## Test/build signals
Build signals include full aic94xx compilation with debug on and off and no missing prototype warnings. Runtime signals include correctly prefixed driver messages, task timeouts using the expected `5*HZ` default, and successful resolution of all libsas callback implementations.
