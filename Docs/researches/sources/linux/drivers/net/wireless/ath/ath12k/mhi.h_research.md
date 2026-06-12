# Research: sources/linux/drivers/net/wireless/ath/ath12k/mhi.h

## Purpose

This header defines ath12k's PCI-facing MHI interface and a small set of MHI/PCIe register offsets used during reset and vector cleanup. It is the contract between the PCI transport code and the MHI implementation.

## Important APIs/Data Structures

- `enum ath12k_mhi_state` lists driver-level MHI lifecycle states: init/deinit, power on/off variants, suspend/resume, RDDM trigger, RDDM, and RDDM completion.
- `ath12k_mhi_start()`, `ath12k_mhi_stop()`, `ath12k_mhi_suspend()`, and `ath12k_mhi_resume()` are PCI power-management entry points.
- `ath12k_mhi_register()` and `ath12k_mhi_unregister()` manage the Linux `mhi_controller`.
- `ath12k_mhi_set_mhictrl_reset()` and `ath12k_mhi_clear_vector()` are reset helpers used by PCI reset sequencing.
- `ath12k_mhi_coredump()` exposes RDDM download to PCI coredump code.

## Control Flow

`pci.c` includes this header and calls registration during probe, start/stop during power-up/down, suspend/resume during system sleep, and reset helpers during software reset. The state enum is consumed by `mhi.c` to validate and apply MHI framework transitions.

## Dependencies

- Includes `pci.h`, which provides `struct ath12k_pci` and pulls in the core ath12k PCI context.
- Depends on Linux MHI types such as `struct mhi_controller`.
- Register offsets assume the PCI BAR access helpers in `pci.c`.

## Integration Points

- PCI transport integration is direct: all public functions here take either `struct ath12k_pci *`, `struct ath12k_base *`, or `struct mhi_controller *`.
- Coredump integration uses `ath12k_mhi_coredump()` from the PCI crash-dump path.
- Reset integration uses `MHICTRL_RESET_MASK` and vector doorbell/status offsets to sanitize target state before firmware download.

## Risks

- The state enum is both an API and a bit index in `ab_pci->mhi_state`; reordering values without auditing bit usage can break transition validation.
- Register offsets are hardware-specific. Sharing this header across new device families requires confirming that offsets remain valid or are abstracted elsewhere.
- Stop semantics distinguish normal power-down from suspend keep-device power-down; collapsing those states can regress resume.

## Test/Build Signals

- Build signal: `pci.c` and `mhi.c` compile with matching prototypes and visible MHI types.
- Runtime signal: PCI probe can register MHI, power up firmware, suspend/resume, power down, and retrieve RDDM dumps through the declared interface.
