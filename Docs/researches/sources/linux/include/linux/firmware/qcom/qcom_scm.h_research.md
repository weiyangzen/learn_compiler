# Research: sources/linux/include/linux/firmware/qcom/qcom_scm.h

## Purpose
This header is the central Qualcomm Secure Channel Manager interface used by Linux drivers to invoke secure firmware services. It declares power, boot, peripheral authentication, secure memory assignment, IOMMU, crypto, HDCP, GPU, QSEECOM, QTEE, and shared-memory bridge entry points.

## Important APIs/Data Structures
- `QCOM_SCM_VERSION()`, CPU power-down constants, permission masks, and HDCP request limits define protocol values.
- `struct qcom_scm_hdcp_req`, `struct qcom_scm_vmperm`, and enums for OCMEM clients, secure device ids, and ICE cipher modes model firmware parameters.
- `struct qcom_scm_pas_context` tracks peripheral authentication state, metadata memory, physical firmware memory, DMA allocation, and TZ-memory mode.
- PAS APIs cover image init, metadata release, memory setup, auth/reset, shutdown, support checks, resource-table extraction, and prepare/auth/reset.
- Other clusters expose MMIO, secure configuration restoration, memory assignment, OCMEM, ICE keys, HDCP, IOMMU, LMH, GPU register setup, shared-memory bridge, QSEECOM, and QTEE calls.

## Control Flow
Callers first check `qcom_scm_is_available()` or feature-specific availability helpers. For remote processors, drivers allocate a PAS context, initialize image metadata, configure memory, authenticate/reset the peripheral, and later shut it down and release metadata. For service calls such as memory assignment or ICE key programming, drivers pass physical addresses, ids, and mode fields directly to the SCM implementation.

## Dependencies
The header depends on Linux error/type/cpumask definitions and Qualcomm SCM device-tree binding constants. Its implementation is external to this header, with some QSEECOM functions conditionally compiled.

## Integration Points
It is consumed across Qualcomm remoteproc, storage crypto, display, GPU, IOMMU, memory-protection, and secure-app drivers. `qcom_qseecom.h` builds on its QSEECOM app send helper, and `qcom_tzmem.h` complements shared-memory use.

## Risks
Most functions cross into secure firmware and require exact physical addresses, sizes, ids, and permissions. Incorrect VM permissions in `qcom_scm_assign_mem()` can expose or revoke memory from the wrong world. Crypto calls need correct key lengths and cipher enums. Optional services may be unavailable and must be gated by availability checks or error handling.

## Test/Build Signals
Compile tests should cover call sites when platform options are enabled and disabled. Runtime signals include `-EINVAL` QSEECOM stubs without `CONFIG_QCOM_QSEECOM`, feature-check failures, secure-firmware return codes, and successful peripheral boot/authentication sequences.
