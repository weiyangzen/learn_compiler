# Research: sources/linux/net/qrtr/Kconfig

## Purpose
Defines build-time configuration switches for Qualcomm IPC Router support and its endpoint transports. It lets the core QRTR socket/name-service code be selected independently from SMD, TUN, and MHI transport adapters.

## Important APIs/Data Structures
- `CONFIG_QRTR` enables the core Qualcomm IPC Router protocol.
- `CONFIG_QRTR_SMD` enables RPMSG/SMD IPC Router channels.
- `CONFIG_QRTR_TUN` enables a userspace-facing QRTR tunneling miscdevice.
- `CONFIG_QRTR_MHI` enables MHI IPC Router channels.

## Control Flow
The menu exposes `QRTR` as a tristate. The transport options are nested under `if QRTR`, so they are only visible when the core protocol is enabled. `QRTR_SMD` depends on RPMSG or compile-test without RPMSG, while `QRTR_MHI` depends on `MHI_BUS`. `QRTR_TUN` has no extra dependency beyond the core.

## Dependencies
Depends on kernel Kconfig infrastructure, RPMSG for SMD, MHI bus support for MHI, and the QRTR Makefile mappings in the same directory.

## Integration Points
The symbols directly select object groups in `sources/linux/net/qrtr/Makefile`: `qrtr.o`, `qrtr-smd.o`, `qrtr-tun.o`, and `qrtr-mhi.o`. The help text also documents that service lookup requires a userspace daemon in deployments using the userspace name-service model.

## Risks
Transport symbols can be enabled as modules independently from the core when dependency combinations permit it, so module load ordering and exported endpoint APIs must remain stable. The SMD compile-test dependency path allows building without RPMSG runtime availability.

## Test/Build Signals
Build matrix signals include `QRTR=y/m`, each transport as built-in/module, RPMSG-disabled compile tests for SMD, MHI-disabled rejection for MHI, and successful linkage against exported endpoint/name-service symbols.
