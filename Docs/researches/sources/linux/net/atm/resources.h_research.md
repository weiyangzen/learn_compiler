# Research: sources/linux/net/atm/resources.h

## Purpose
`resources.h` declares the ATM device registry interface shared by resource management, ioctl handling, proc output, sysfs, and common VCC code.

## Important APIs/Data Structures
It exports `atm_devs` and `atm_dev_mutex`, declares `atm_getnames`, `atm_dev_ioctl`, `atm_dev_seq_start`, `atm_dev_seq_stop`, `atm_dev_seq_next`, `atm_proc_dev_register`, `atm_proc_dev_deregister`, `atm_register_sysfs`, and `atm_unregister_sysfs`. The primary external data structure is `struct atm_dev`.

## Control Flow
The header controls conditional compilation for proc support. With `CONFIG_PROC_FS`, proc register/deregister and seq iterator prototypes are available. Without procfs, per-device proc registration becomes inline no-op behavior, allowing resource registration to remain unconditional.

## Dependencies
It includes `linux/atmdev.h` and `linux/mutex.h`; proc prototypes include `linux/proc_fs.h` only under `CONFIG_PROC_FS`.

## Integration Points
`resources.c` implements registry and ioctl functions. `proc.c` implements proc-specific functions. `common.c` and `ioctl.c` consume the registry APIs, while sysfs support is implemented elsewhere but declared here for registration sequencing.

## Risks
The global device list and mutex are externally visible, so consumers must respect locking conventions. Proc no-op behavior must remain consistent with `resources.c`, which calls proc registration regardless of configuration.

## Test/Build Signals
Build with procfs enabled and disabled to validate prototypes and inlines. Link tests should cover resource management plus sysfs implementation. Runtime signals are correct device listing under procfs and no proc dependencies when procfs is absent.
