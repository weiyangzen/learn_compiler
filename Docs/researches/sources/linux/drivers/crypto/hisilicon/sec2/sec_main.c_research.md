# Research: sources/linux/drivers/crypto/hisilicon/sec2/sec_main.c

## Purpose
This file is the SEC2 PCI driver and device-management layer. It discovers SEC hardware, configures the HiSilicon queue manager, initializes user-domain and cache policy registers, handles debugfs and RAS/error plumbing, manages SR-IOV and UACCE integration, and coordinates crypto algorithm registration through the SEC crypto layer.

## Important APIs/Data Structures
- `sec_create_qps()` and `sec_destroy_qps()` provide queue-pair allocation and release services to `sec_crypto.c`.
- `sec_get_alg_bitmap()` combines high and low capability registers into the 64-bit algorithm bitmap used to advertise hardware crypto support.
- `struct hisi_qm_list sec_devices` ties the SEC device family into the shared HiSilicon queue-manager infrastructure and points registration hooks at `sec_register_to_crypto()` and `sec_unregister_from_crypto()`.
- Capability tables `sec_basic_info[]` and `sec_cap_query_info[]` define the register map and per-version masks used for feature discovery and debug exposure.
- `sec_err_ini` packages the SEC-specific hardware-init and error-handling callbacks that the shared queue-manager reset and RAS code consumes.
- Debug-related structures and arrays such as `sec_dfx_labels`, `sec_dfx_regs`, and `sec_hw_errors` define what counters and registers are surfaced through debugfs and what hardware faults are logged.

## Control Flow
- Module init starts in `sec_init()`, initializes the device list, creates the debugfs root, and registers the PCI driver.
- On device probe, `sec_probe()` allocates `struct sec_dev`, initializes the queue manager with `sec_qm_init()`, checks whether IOMMU paging is active, performs PF-specific hardware bring-up via `sec_probe_init()`, starts the QM, initializes debugfs, adds the device to the SEC family list, registers crypto algorithms through `hisi_qm_alg_register()`, optionally registers UACCE, and optionally enables VFs.
- `sec_qm_init()` sets PF/VF queue geometry, loads capability tables, exposes channel names, and advertises supported algorithm classes to the shared QM layer using `hisi_qm_set_algs()`.
- PF hardware initialization flows through `sec_set_user_domain_and_cache()` and `sec_engine_init()`, which set AXI user/cache attributes, initialize SEC memory, enable TRNG support in the control register, configure SVA and prefetch behavior, enable cores from capability registers, set endian mode, and enable clock gating.
- Error management is routed through callbacks like `sec_hw_error_enable()`, `sec_get_err_result()`, `sec_dev_is_abnormal()`, `sec_disable_axi_error()`, and `sec_enable_axi_error()`. These functions translate SEC-specific registers into the generic queue-manager reset protocol.
- Removal unwinds the same layers in reverse: PM uninit, wait for in-flight work, unregister crypto, remove from the device list, disable SR-IOV, tear down debugfs, stop the QM, uninitialize PF extras, and finally uninitialize the QM itself.

## Dependencies
- Heavily depends on the shared HiSilicon accelerator/QM framework for queue setup, algorithm registration, reset sequencing, PM hooks, debug register dumping, SR-IOV management, and generic error handling.
- Depends on the SEC crypto layer in `sec_crypto.c` through the algorithm registration callbacks and queue-allocation helpers consumed by transform contexts.
- Uses Linux PCI, runtime PM, IOMMU, debugfs, ACPI, and topology APIs.
- Consumes capability and algorithm categorization data from local arrays in this file and registration entry points declared in `sec_crypto.h`.

## Integration Points
- Integrates downward with SEC hardware registers for engine init, SVA prefetch, clock gating, RAS masks, and debug register snapshots.
- Integrates upward with the Linux crypto subsystem only indirectly via `hisi_qm_alg_register()`, which invokes `sec_register_to_crypto()`.
- Integrates with UACCE when `uacce_mode` enables user-space accelerator exposure.
- Integrates with IOMMU state by recording whether paging mode is active; that value later influences pbuf use in `sec_crypto.c`.
- Exports `hisi_sec_get_pf_driver()` so other in-tree code can retrieve the SEC PF PCI driver object.

## Risks
- Version-specific behavior is spread across many conditionals (`QM_HW_V1`, `QM_HW_V2`, `QM_HW_V3`), so incorrect capability assumptions can misprogram queues, error masks, or SVA features.
- Probe success depends on long multi-stage initialization. Partial failures must unwind QM state, debugfs state, crypto registration, and SR-IOV state in the correct order.
- The file uses capability-table indices as contract values. Any drift between enum ordering and capability array ordering would misread hardware features.
- Error recovery and “abnormal device” detection feed into shared reset logic; incorrect masks could cause missed resets or unnecessary device fencing.

## Test/Build Signals
- Build signals include successful compilation as the SEC core object and successful linkage against QM, debugfs, PCI, and UACCE support.
- Runtime success signals include probe completing, debugfs nodes appearing under `hisi_sec2`, algorithm registration succeeding, and optional UACCE registration working.
- Runtime failure signals include probe-time logs such as failed memory init, failed capability pre-store, failed QM start, or repeated hardware error logs from `sec_log_hw_error()`.

