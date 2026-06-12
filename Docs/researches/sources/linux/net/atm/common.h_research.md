# Research: sources/linux/net/atm/common.h

## Purpose
`common.h` is the private ATM core interface shared by PVC, SVC, proc, sysfs, and common socket code. It exposes VCC lifecycle, data path, socket option, ioctl, protocol-family init, proc/sysfs init, SVC QoS, and device VCC-release entry points.

## Important APIs/Data Structures
The header declares `vcc_create`, `vcc_release`, `vcc_connect`, `vcc_recvmsg`, `vcc_sendmsg`, `vcc_poll`, `vcc_ioctl`, `vcc_compat_ioctl`, `vcc_setsockopt`, `vcc_getsockopt`, `vcc_process_recv_queue`, `atmpvc_init`, `atmsvc_init`, `atm_sysfs_init`, `atm_proc_init`, `svc_change_qos`, and `atm_dev_release_vccs`. The data structures are mostly external, especially `struct socket`, `struct atm_vcc`, `struct atm_qos`, and kernel `poll_table`.

## Control Flow
The header defines the call graph boundary rather than runtime control flow. PVC/SVC families call into the common VCC operations for normal sockets. ATM core initialization calls `atmpvc_init`, `atmsvc_init`, `atm_proc_init`, and `atm_sysfs_init`, while exit paths call the matching unregister functions. When `CONFIG_PROC_FS` is disabled, proc init/exit become no-op inline functions.

## Dependencies
It includes `linux/net.h` and `linux/poll.h`, and relies on ATM types supplied by users of the header. The proc conditionals depend on `CONFIG_PROC_FS`.

## Integration Points
`pvc.c` and `svc.c` use this header to populate `proto_ops`. `common.c` implements most declared VCC APIs. `proc.c` implements the proc hooks. `resources.c` invokes `atm_dev_release_vccs` during device deregistration. `pppoatm.c` uses `vcc_process_recv_queue` after installing backend callbacks.

## Risks
Because this is a private internal ABI, prototype drift breaks cross-file compilation quickly. Compat ioctl declarations are only meaningful under `CONFIG_COMPAT`, so call sites must guard them consistently. The proc no-op inlines mean code must not assume proc entries exist when procfs is disabled.

## Test/Build Signals
Build coverage should include `CONFIG_ATM`, `CONFIG_PROC_FS` on/off, and `CONFIG_COMPAT` on/off. Good signals are no missing prototypes, no mismatched function signatures between common/PVC/SVC/proc files, and clean module link of ATM core.
