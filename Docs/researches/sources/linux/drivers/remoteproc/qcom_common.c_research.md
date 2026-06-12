# Research: sources/linux/drivers/remoteproc/qcom_common.c

## Purpose
This file provides common Qualcomm remoteproc helper functionality. It supports minidump-based coredumps, GLINK and SMD subdevices, SSR notifier chains, ELF dump segment registration, and PD Mapper auxiliary-device lifecycle hooks for Qualcomm peripheral image loader drivers.

## Important APIs/data structures
Internal minidump structures describe global and subsystem tables of contents and region entries stored in SMEM. `struct qcom_ssr_subsystem` tracks a named SSR notifier list. Public helper functions include `qcom_minidump()`, `qcom_add/remove_glink_subdev()`, `qcom_register_dump_segments()`, `qcom_add/remove_smd_subdev()`, `qcom_register/unregister_ssr_notifier()`, `qcom_add/remove_ssr_subdev()`, and `qcom_add/remove_pdm_subdev()`.

## Control flow
`qcom_minidump()` reads the SBL minidump ToC from SMEM, validates subsystem state and encryption completion, replaces normal coredump segments with minidump regions, runs section-based coredump, and cleans up. GLINK/SMD add functions discover child DT nodes and install rproc subdev start/stop hooks that register or unregister messaging edges. SSR helpers maintain a global list of named notifier chains and call them during rproc prepare/start/stop/unprepare. PDM helpers create an auxiliary `pd-mapper` device during prepare and remove it during unprepare.

## Dependencies
The file depends on remoteproc internals, Qualcomm SMEM, MDT loader flags, GLINK SMEM, SMD, QCOM SSR public notifier types, auxiliary bus, notifier/SRCU infrastructure, device tree, firmware ELF headers, and Linux memory allocation/I/O APIs.

## Integration points
Qualcomm platform-specific remoteproc drivers include `qcom_common.h` and embed the subdev state structures declared there. Remoteproc core invokes registered subdev callbacks at lifecycle transitions. External clients register SSR notifiers by subsystem name and receive pre/post powerup/shutdown events.

## Risks
Minidump handling temporarily replaces the rproc dump segment list and must clean it on all paths. SMEM minidump data is firmware-provided, so invalid physical addresses or sizes can break region mapping. SSR subsystem records are globally allocated and not freed here. GLINK/SMD child-node lookup is optional, so missing DT nodes silently skip those transports.

## Test/build signals
Build with Qualcomm remoteproc helpers, SMEM, GLINK/SMD, auxiliary bus, and remoteproc. Runtime signals include subdev registration, GLINK/SMD edge creation on start, SSR notifier callbacks in the expected order, ELF dump segment registration excluding hash segments, minidump fallback to normal coredump when ToC is unavailable, and PD Mapper auxiliary device creation/removal.
