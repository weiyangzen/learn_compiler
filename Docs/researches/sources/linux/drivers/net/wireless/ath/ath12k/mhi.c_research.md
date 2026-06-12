# Research: sources/linux/drivers/net/wireless/ath/ath12k/mhi.c

## Purpose

This file adapts the Linux MHI controller framework to ath12k PCI devices. It registers the MHI controller, supplies firmware images and MSI vectors, manages MHI power-state transitions, clears hardware vector/status registers around resets, and translates MHI crash callbacks into ath12k recovery work.

## Important APIs/Data Structures

- `ath12k_mhi_register()` allocates and configures `struct mhi_controller` from PCI/ath12k state.
- `ath12k_mhi_start()` and `ath12k_mhi_stop()` drive `mhi_prepare_for_power_up()`, `mhi_sync_power_up()`, power-down variants, and `mhi_unprepare_after_power_down()`.
- `ath12k_mhi_suspend()` and `ath12k_mhi_resume()` wrap MHI PM transitions.
- `ath12k_mhi_coredump()` invokes `mhi_download_rddm_image()` for crash dump capture.
- `ab_pci->mhi_state` records coarse ath12k MHI state bits from `enum ath12k_mhi_state`; `ab_pci->mhi_pre_cb` suppresses duplicate RDDM recovery scheduling.

## Control Flow

Registration starts with `mhi_alloc_controller()`, fills device, MMIO, RDDM, DMA, runtime, status-callback, and register-access fields, chooses AMSS firmware data from bundled firmware or a legacy `mhi.bin` path, obtains the `"MHI"` MSI assignment from PCI code, and calls `mhi_register_controller()`.

Power-up calls `ath12k_mhi_set_state(ATH12K_MHI_INIT)` followed by `ATH12K_MHI_POWER_ON`. The state helper first validates the transition against `ab_pci->mhi_state`, calls the matching MHI framework function, and then mutates the state bits. Stop uses `POWER_OFF_KEEP_DEV` during suspend as a resume workaround, otherwise `POWER_OFF`, then `DEINIT`.

Status callbacks log MHI events. `MHI_CB_EE_RDDM` sets crash/recovery flags and queues `ab->reset_work` unless the device is unregistering or the previous callback was already RDDM. `MHI_CB_SYS_ERROR` reports a firmware crash.

## Dependencies

- Linux MHI, MSI, PCI, and firmware interfaces.
- `pci.c` for register read/write, MSI assignment, and MHI vector IRQ mapping.
- `core.h` and ath12k firmware state for bundled AMSS/M3 metadata, hardware parameters, workqueues, and recovery flags.
- Hardware registers from `mhi.h` such as `MHISTATUS`, `MHICTRL`, and TX/RX vector doorbell/status offsets.

## Integration Points

- PCI probe calls `ath12k_mhi_register()` after MSI allocation and before core init; PCI power-up calls `ath12k_mhi_start()`.
- PCI suspend/resume and power-down paths call the MHI suspend/resume/stop wrappers.
- Coredump support in `pci.c` calls `ath12k_mhi_coredump()` to fetch RDDM content.
- Recovery integrates through `ATH12K_FLAG_CRASH_FLUSH`, `ATH12K_FLAG_RECOVERY`, and `ab->reset_work`.

## Risks

- MHI state-bit validation is the main guard against illegal power sequencing; bypassing it can leave the controller half-prepared or powered down with stale state.
- Firmware image selection depends on OTP board ID and dual-MAC bits. Missing dual-MAC firmware returns `-ENOENT` rather than falling back.
- MSI assignment must match the PCI MSI configuration; single-vector mode intentionally uses shared/non-balancing flags.
- Duplicate RDDM callbacks are suppressed, so `mhi_pre_cb` updates must remain correct to avoid missed or repeated recovery attempts.

## Test/Build Signals

- Build signal: MHI framework symbols and ath12k PCI helpers resolve, including `mhi_register_controller()` and MSI APIs.
- Boot signal: logs show successful MHI registration, MHI power-on to mission mode, and firmware download.
- Suspend/resume signal: `POWER_OFF_KEEP_DEV`, `mhi_pm_suspend()`, and `mhi_pm_resume()` complete without QRTR/channel timeouts.
- Crash signal: RDDM events queue recovery once and coredump download can retrieve RDDM data.
