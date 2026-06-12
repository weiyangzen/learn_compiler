# Research: sources/linux/drivers/firmware/qcom/qcom_scm.c

## Purpose
This is the core Qualcomm Secure Channel Manager driver. It exposes Linux APIs for secure monitor calls used by boot, remote processors, memory ownership, IOMMU/SMMU, inline encryption, HDCP, OCMEM, LMH, GPU setup, QSEECOM, QTEE object invocation, Gunyah watchdog discovery, waitqueue interrupts, and download mode.

## Important APIs/Data Structures
`struct qcom_scm` stores device state, clocks, interconnect path, waitqueue completions, reset controller, download-mode address, TZMem pool, and waitqueue count. Public exports include `qcom_scm_is_available()`, boot address/powerdown helpers, PAS context and lifecycle helpers, secure IO read/write, memory assignment, ICE and wrapped-key helpers, HDCP, SMMU/LMH/GPU helpers, SHM Bridge helpers, QSEECOM app helpers, and QTEE invoke/callback helpers. `struct qcom_scm_desc` and `struct qcom_scm_res` from `qcom_scm.h` are the common call ABI.

## Control Flow
Probe allocates state, maps optional download-mode storage, acquires interconnect and clocks, registers a PAS reset controller, initializes reserved memory, enables TZMem, creates the SCM mempool, queries waitqueue information, requests a waitqueue IRQ if available, publishes `__scm` with release semantics, probes the SCM convention, applies download/SDI policy, and initializes QSEECOM, QTEE, and Gunyah watchdog child devices.

Every service constructs a `qcom_scm_desc`, enables clocks/interconnect when needed, calls `qcom_scm_call()` or `qcom_scm_call_atomic()`, and maps firmware results to Linux return values. Convention probing tests ARM64, ARM32, then legacy availability. QSEECOM calls are serialized by a dedicated mutex. Waitqueue IRQ handling queries pending contexts and completes matching waiters.

## Dependencies
The file depends on SMCCC/legacy transports, TZMem, clocks, interconnects, reserved memory, DT, reset controller, remoteproc resource tables, interrupts, kernel parameters, firmware headers, and optional QSEECOM/SMCCC discovery support.

## Integration Points
Many Qualcomm platform drivers call these exports for remoteproc authentication, storage encryption, display HDCP, secure memory assignment, SMMU configuration, watchdog/QTEE device creation, and EFI-variable access through QSEECOM. The platform driver matches `qcom,scm` plus legacy compatibles and initializes at `subsys_initcall`.

## Risks
This file is a large security boundary wrapper: wrong argument flags, buffer allocation type, or physical address calculation can expose memory incorrectly to TrustZone. Global `__scm` means callers must check availability or rely on probe ordering. Download mode writes affect reboot behavior. QSEECOM is allowlisted because reentrant/listener handling is incomplete. Waitqueue contexts must be bounded by `wq_cnt`.

## Test/Build Signals
Build requires all composite SCM objects. Runtime signals include convention logging, SCM probe success, working remoteproc PAS load/auth/shutdown, secure memory assignment, ICE key operations, QSEECOM version discovery on allowlisted systems, waitqueue IRQ handling without invalid context warnings, and clean shutdown disabling download mode. In this local source view, earlier suspected duplicate lines are not present around PAS init.
