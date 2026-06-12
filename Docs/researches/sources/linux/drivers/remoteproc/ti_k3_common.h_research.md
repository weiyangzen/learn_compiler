# Research: sources/linux/drivers/remoteproc/ti_k3_common.h

## Purpose
This header defines shared TI K3 remoteproc data structures and function prototypes for K3 DSP/M4 platform drivers and common code. It is the private contract between `ti_k3_common.c`, `ti_k3_dsp_remoteproc.c`, and `ti_k3_m4_remoteproc.c`.

## Important APIs/Data Structures
Key data structures are `struct k3_rproc_mem`, `struct k3_rproc_mem_data`, `struct k3_rproc_dev_data`, and `struct k3_rproc`. `KEYSTONE_RPROC_LOCAL_ADDRESS_MASK` documents the 16 MiB local address mask used by this driver family. Prototypes cover mailbox callback/kick, reset/release, mailbox request, prepare/unprepare/start/stop/attach/detach, loaded resource-table access, address translation, memory-resource parsing, reserved-memory initialization, and TI-SCI processor handle release.

## Control Flow
The header itself has no runtime flow, but it shapes probe-time and lifecycle flow. Platform probe code fills `struct k3_rproc` with device, remoteproc, TI-SCI, reset, mailbox, and device-data pointers. Common lifecycle callbacks then use those fields consistently for boot, stop, memory translation, and IPC-only attach mode.

## Dependencies
The header depends on remoteproc-facing types, reset controls, TI-SCI handles, mailbox clients, and platform devices supplied by included C files. It intentionally keeps only declarations and structure definitions, leaving implementation to `ti_k3_common.c`.

## Integration Points
K3 DSP and M4 drivers include this header to define their compatible-specific memory arrays and to wire common callbacks into `struct rproc_ops`. `ti_k3_common.c` includes it as the authoritative layout for its exported helpers.

## Risks
Because `struct k3_rproc` contains many cross-subsystem handles, initialization order in consumers matters: common callbacks assume `dev`, `rproc`, `data`, TI-SCI, reset, mailbox, and memory arrays are populated before use. `struct k3_rproc_dev_data` must accurately describe internal memories and reset behavior; wrong `uses_lreset` or boot alignment changes reset sequencing and boot validation.

## Test/Build Signals
Compile-time signal is successful sharing of one layout across all K3 source files. Runtime validation is indirect: K3 drivers should probe, map all declared memories, request TI-SCI/reset/mailbox resources, and boot or attach according to initial power state.
