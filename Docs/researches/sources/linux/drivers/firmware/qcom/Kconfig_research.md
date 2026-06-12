# Research: sources/linux/drivers/firmware/qcom/Kconfig

## Purpose
This Kconfig file defines Qualcomm firmware driver configuration for SCM, TrustZone memory allocation, QSEECOM, and the UEFI secure-app client. It controls which Qualcomm secure firmware interfaces are built and which allocator policy is used for buffers shared with TrustZone.

## Important APIs/Data Structures
The important configuration symbols are `QCOM_SCM`, `QCOM_TZMEM`, `QCOM_TZMEM_MODE_GENERIC`, `QCOM_TZMEM_MODE_SHMBRIDGE`, `QCOM_QSEECOM`, and `QCOM_QSEECOM_UEFISECAPP`. `QCOM_SCM` selects `QCOM_TZMEM`; `QCOM_TZMEM` selects `GENERIC_ALLOCATOR`; `QCOM_QSEECOM` requires built-in SCM and selects `AUXILIARY_BUS`; `QCOM_QSEECOM_UEFISECAPP` depends on EFI and QSEECOM.

## Control Flow
Configuration starts with the core SCM and TZMem symbols, then presents a mutually exclusive allocator mode choice. Generic mode uses page-aligned, non-cacheable, physically contiguous memory. SHM Bridge mode additionally asks firmware to mark shared memory as SHM Bridge buffers. Optional QSEECOM support then enables discovery of Secure Execution Environment apps, and the UEFI secure app option layers EFI variable support on top.

## Dependencies
The file depends on kernel Kconfig infrastructure, generic allocator support, auxiliary bus support, EFI support, and the implementation files in the same directory. Its choices feed preprocessor paths in `qcom_tzmem.c`, `qcom_scm.c`, and QSEECOM client files.

## Integration Points
The symbols are consumed by `drivers/firmware/qcom/Makefile` to choose build objects. Public headers under `include/linux/firmware/qcom/` expose the APIs to remoteproc, storage, display, watchdog, EFI, and other Qualcomm platform drivers when the corresponding symbols are enabled.

## Risks
`QCOM_QSEECOM` depends on `QCOM_SCM=y`, so modular SCM builds cannot enable QSEECOM as written. SHM Bridge mode changes the contract for all TrustZone-shared buffers: callers must use TZMem or firmware can reject buffers. Selecting UEFI secure app support on systems without the secure app should be harmless only because runtime discovery gates client registration.

## Test/Build Signals
Build signals are object inclusion in `qcom-scm.o`, `qcom_tzmem.o`, `qcom_qseecom.o`, and `qcom_qseecom_uefisecapp.o`. Runtime signals include SCM probe logs, TZMem allocator enablement, QSEECOM version discovery, and efivarfs availability on supported Qualcomm machines.
