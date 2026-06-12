# Research: sources/linux/net/atm/proc.c

## Purpose
`proc.c` implements `/proc/net/atm` reporting for ATM devices, PVCs, SVCs, all VCCs, and optional per-device driver proc output. It is observability code for ATM state, statistics, socket queues, addressing, and reference counts.

## Important APIs/Data Structures
The file defines `atm_proc_root`, seq operations for `devices`, `pvc`, `svc`, and `vc`, plus `atm_proc_dev_register`, `atm_proc_dev_deregister`, `atm_proc_init`, and `atm_proc_exit`. It uses `struct vcc_state` to walk `vcc_hash` buckets, and `struct atm_dev` lists are traversed through seq helpers from `resources.c`.

## Control Flow
`atm_proc_init` creates `/proc/net/atm`, then seq files for global device and VCC views. VCC seq iteration acquires `vcc_sklist_lock`, walks buckets, filters by family for PVC/SVC files, and formats entries with helper functions. Device seq iteration locks `atm_dev_mutex` through `atm_dev_seq_start/stop`. Per-device proc entries are created on device registration when the driver supplies `ops->proc_read`, and `proc_dev_atm_read` delegates reads to that hook using a temporary page.

## Dependencies
The file depends on procfs and seq_file APIs, `resources.h` for device list iterators, `common.h` for init prototypes and VCC globals, `signaling.h` for signaling state visibility, and ATM/netdevice definitions.

## Integration Points
`common.c` calls proc init/exit during ATM subsystem lifecycle. `resources.c` calls per-device proc register/deregister when ATM devices appear or disappear. Proc readers observe VCCs created by PVC/SVC/common code and driver stats updated by raw/AAL paths.

## Risks
The VCC walker holds a read lock across seq iteration and must not dereference removed sockets outside lock coverage. The per-device proc read path trusts driver-reported length and rejects values larger than user count, so driver hooks must follow the contract. Pointer formatting uses `%pK`, so kernel pointer visibility depends on kernel pointer restrictions.

## Test/Build Signals
Build with `CONFIG_PROC_FS=y` and disabled through `common.h` inlines. Runtime signals include readable `/proc/net/atm/devices`, `pvc`, `svc`, and `vc`, stable output while VCCs are created/destroyed, per-device proc entries appearing only for drivers with `proc_read`, and no lockdep warnings during concurrent ATM teardown.
