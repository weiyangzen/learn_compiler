# Research: sources/linux/drivers/s390/char/hmcdrv_mod.c

## Purpose
Implements the loadable HMC drive DVD access module initialization and teardown sequence. It wires the FTP transport, cache layer, and character/block device facade into one module.

## Important APIs/Data Structures
The only local state is module parameter `hmcdrv_mod_cachesize`, exposed as `cachesize` and defaulted from `HMCDRV_CACHE_SIZE_DFLT`. Entry points are `hmcdrv_mod_init()` and `hmcdrv_mod_exit()`, registered through `module_init` and `module_exit`.

## Control Flow
Initialization first calls `hmcdrv_ftp_probe()` without cache to verify the backend. If probing succeeds, it starts the cache with the requested size. It then initializes the device layer. If device initialization fails, the cache is shut down before returning the error. Exit tears down the device layer first, then the cache.

## Dependencies
Depends on `hmcdrv_ftp.h`, `hmcdrv_dev.h`, and `hmcdrv_cache.h`. Kernel module metadata and module parameter support come from `<linux/module.h>` and `<linux/moduleparam.h>`.

## Integration Points
This is the module-level integration point for the HMC drive stack. It delegates all real transport work to FTP and all user-visible operations to the device/cache layers.

## Risks
Only cache cleanup is performed on `hmcdrv_dev_init()` failure; this is correct only if device init cannot partially require FTP shutdown through this module. A bad `cachesize` can alter memory footprint because the parameter is accepted directly by cache startup.

## Test/Build Signals
Module build checks that all HMC drive layer symbols are available. Runtime signals are module load success, probe failure errno, cache startup failure, and clean unload without leaked device/cache state.
