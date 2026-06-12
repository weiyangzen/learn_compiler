# Research: sources/linux/drivers/crypto/hisilicon/zip/zip_main.c

## Purpose
This file is the HiSilicon ZIP PCI/core driver. It initializes the queue manager, configures compression/decompression engines and optional DAE support, exposes debugfs and capability data, manages RAS/error recovery, handles SR-IOV and UACCE integration, and registers the ZIP crypto algorithms through the shared QM framework.

## Important APIs/Data Structures
- `zip_create_qps()` is the queue-allocation service consumed by `zip_crypto.c`.
- `hisi_zip_alg_support()` checks the driver algorithm capability bitmap and gates registration of `deflate` and `lz4`.
- `struct hisi_qm_list zip_devices` connects this driver to the shared QM algorithm registration path using `hisi_zip_register_to_crypto()` and `hisi_zip_unregister_from_crypto()`.
- Capability tables `zip_basic_cap_info[]` and `zip_cap_query_info[]` define per-version register interpretation for core counts, enable bitmaps, and supported algorithm classes.
- `hisi_zip_err_ini` is the ZIP-specific error/recovery callback bundle used by the QM reset layer.
- Debug structures such as `zip_dfx_files`, `hzip_dfx_regs`, and `hzip_diff_regs[]` define debugfs counters and register ranges.

## Control Flow
- Module init in `hisi_zip_init()` sets up the device list and global debugfs root, then registers the PCI driver.
- Probe allocates `struct hisi_zip`, initializes the QM in `hisi_zip_qm_init()`, performs PF-specific bring-up in `hisi_zip_probe_init()`, starts the QM, initializes debugfs, adds the device to the family list, registers crypto algorithms through `hisi_qm_alg_register()`, optionally registers UACCE, optionally enables VFs, and then enables PM handling.
- Hardware-init flow in `hisi_zip_set_user_domain_and_cache()` configures QM AXI user/cache behavior, ZIP port caching, data/SGL user attributes, SVA prefetch, compression/decompression core enable bits, writeback caching, high-performance and literal-length modes, clock gating, and finally DAE init.
- Error handling is split between ZIP core and DAE. ZIP-specific functions decode and clear ZIP hardware errors, while `hisi_zip_get_err_result()` merges ZIP and DAE results into a single reset decision.
- Debugfs setup creates controller knobs, core register views, capability dumps, per-driver counters, and “last register” snapshots used during reset diagnosis.
- Remove unwinds PM, waits for active tasks, unregisters crypto, removes the device from the family list, disables SR-IOV, tears down debugfs, stops the QM, and uninitializes PF-specific state.

## Dependencies
- Shared HiSilicon QM infrastructure for queue management, algorithm registration, error recovery, PM, SR-IOV, and debug register dumping.
- ZIP crypto layer in `zip_crypto.c` for actual acomp registration and request execution.
- DAE support layer in `dae_main.c` for optional algorithm naming and error handling.
- Linux PCI, runtime PM, debugfs, UACCE, and topology helpers.

## Integration Points
- Integrates downward with ZIP hardware registers for core enablement, cache policy, SVA/prefetch, error masks, and debug snapshots.
- Integrates upward with the crypto subsystem indirectly through `hisi_qm_alg_register()` and `zip_devices`.
- Integrates with user-space acceleration through `uacce_mode` and DAE algorithm-name augmentation.
- Exports `hisi_zip_get_pf_driver()` so other components can reference the PF driver object.

## Risks
- There is substantial version-specific logic around PF/VF queue sizing, capability bitmaps, SVA, clock gating, and DAE behavior; capability or version mismatches will misconfigure hardware.
- ZIP and DAE recovery paths are coupled. A change in one side’s error mask or reset semantics can destabilize the combined `get_err_result()` outcome.
- The debugfs/register-snapshot path depends on capability-derived core counts and base-address calculations. Incorrect core-count extraction would make debug accesses invalid.
- Probe and remove have long unwind chains similar to SEC; ordering mistakes can leave registered algorithms, UACCE state, or SR-IOV state behind.

## Test/Build Signals
- Build signals include successful linkage of `zip_main.o`, `zip_crypto.o`, and `dae_main.o` into `hisi_zip.o`.
- Runtime success signals include successful probe, capability-table population, algorithm registration, debugfs tree creation under `hisi_zip`, and expected channel names (`COMPRESS`, `DECOMPRESS`, `DAE`).
- Failure signals include capability pre-store failures, QM start failures, DAE init failures, hardware error logs from `hisi_zip_log_hw_error()`, or reset-triggering results from `hisi_zip_get_err_result()`.

