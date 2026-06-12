# Research: sources/linux/drivers/remoteproc/qcom_common.h

## Purpose
This header declares shared Qualcomm remoteproc helper state and function prototypes used by platform-specific Qualcomm remoteproc drivers. It abstracts common messaging subdevices, SSR notifications, minidumps, PD Mapper setup, and optional sysmon integration.

## Important APIs/data structures
`struct qcom_rproc_glink` stores a remoteproc subdev, SSR name, device/node, and GLINK SMEM edge. `struct qcom_rproc_subdev` is the SMD equivalent. `struct qcom_rproc_ssr` wraps SSR notifier state. `struct qcom_rproc_pdm` tracks PD Mapper auxiliary device state. Function prototypes cover minidump, GLINK/SMD/SSR/PDM add and remove helpers, dump-segment registration, and sysmon add/remove/shutdown-ack helpers.

## Control flow
The header has no executable flow. It defines structures that platform drivers embed and pass to helper functions, which then register remoteproc subdev callbacks into the core lifecycle.

## Dependencies
It includes remoteproc types, remoteproc internals, and Qualcomm QMI types, and forward-declares GLINK and sysmon types. Sysmon declarations compile to no-op inline stubs when `CONFIG_QCOM_SYSMON` is disabled.

## Integration points
Platform drivers such as Qualcomm ADSP, PAS, MSS, WCNSS, and Q6V5 variants can include this header to add common subdevices without reimplementing GLINK/SMD/SSR/PDM plumbing. The helper structs bridge driver-owned memory with remoteproc subdev callbacks.

## Risks
The structures must stay synchronized with `qcom_common.c` container-of usage. Sysmon no-op stubs can hide missing functionality in builds without `CONFIG_QCOM_SYSMON`, so callers must tolerate `NULL` and false shutdown ACKs. The header includes an internal remoteproc header, which ties users to non-public remoteproc internals.

## Test/build signals
Build validation includes both sysmon-enabled and sysmon-disabled configurations. Runtime validation appears in platform drivers successfully adding/removing GLINK, SMD, SSR, PDM, and sysmon subdevices through the declared interfaces.
