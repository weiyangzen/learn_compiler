# Research: sources/linux/net/atm/ioctl.c

## Purpose
`ioctl.c` centralizes ATM socket ioctl handling. It handles generic VCC ioctls, attaches the userspace ATM signaling daemon, dispatches pluggable backend ioctls, forwards device ioctls to resource code, and translates selected 32-bit compat ioctl numbers.

## Important APIs/Data Structures
The extension mechanism is `struct atm_ioctl` instances stored in `ioctl_list` under `ioctl_mutex`. Public APIs are `register_atm_ioctl`, `deregister_atm_ioctl`, `vcc_ioctl`, and `vcc_compat_ioctl`. Important ioctl families include `SIOCOUTQ`, `SIOCINQ`, `ATMSIGD_CTRL`, `ATM_SETBACKEND`, `ATM_GETNAMES`, ATM device interface ioctls, SONET ioctls, and compat mappings.

## Control Flow
`vcc_ioctl` calls `do_vcc_ioctl` in native mode. That function first handles direct socket queries and privileged signaling/backend commands. If not handled, it walks registered extension handlers and stops when one returns anything other than `-ENOIOCTLCMD`. Remaining commands are split into `ATM_GETNAMES` or per-device `atm_dev_ioctl` calls with user-buffer and length extraction. `vcc_compat_ioctl` first tries compat-aware `do_vcc_ioctl`, then maps old 32-bit ATM ioctl numbers through helper conversion functions.

## Dependencies
The file depends on ATM UAPI constants, `resources.h` for `atm_getnames` and `atm_dev_ioctl`, `signaling.h` for `sigd_attach`, module loading for PPP/BR2684 backends, and `net/compat.h` when compat is enabled.

## Integration Points
PVC and SVC `proto_ops` route socket ioctls here. Backend modules such as PPPoATM register an `atm_ioctl` handler. ATM device drivers receive fallback device ioctls through `atm_dev_ioctl`. `ATMSIGD_CTRL` binds a VCC as the signaling daemon transport.

## Risks
The signaling control path intentionally passes kernel VCC pointers through a userspace protocol and therefore requires both `CAP_NET_ADMIN` and `CAP_SYS_RAWIO`; weakening this would be unsafe. Compat handling is explicitly duplicated and incomplete, so changes need 32-bit userspace testing. Extension dispatch must preserve module refs while invoking registered handlers.

## Test/Build Signals
Build with `CONFIG_COMPAT` both enabled and disabled. Runtime signals include correct `SIOCINQ/SIOCOUTQ`, successful `ATM_GETNAMES`, device ioctl pass-through, PPPoATM backend registration and `ATM_SETBACKEND`, privilege rejection for signaling attach, and compat ioctl translation tests from 32-bit tools.
