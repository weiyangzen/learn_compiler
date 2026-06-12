# Research: sources/linux/drivers/bus/mhi/host/pci_generic.c

## Purpose
`pci_generic.c` is the transport-specific host controller for MHI over PCIe. It describes many modem/platform channel/event topologies, claims PCI resources, configures DMA and IRQ vectors, instantiates the generic MHI controller, manages runtime/system PM, performs health monitoring and crash recovery, and bridges PCI error handling into the generic MHI state machine.

## Important APIs/Data Structures
- Device-description tables are built from `struct mhi_pci_dev_info`, many `struct mhi_channel_config` / `struct mhi_event_config` arrays, and the `mhi_pci_id_table[]` PCI match table.
- Runtime state lives in `struct mhi_pci_device`, which embeds `struct mhi_controller`, cached PCI state, recovery work, a health-check timer, and status bits `MHI_PCI_DEV_STARTED` / `MHI_PCI_DEV_SUSPENDED`.
- Core controller glue helpers are `mhi_pci_claim()`, `mhi_pci_get_irqs()`, `mhi_pci_read_reg()`, `mhi_pci_write_reg()`, `mhi_pci_runtime_get()`, and `mhi_pci_runtime_put()`.
- Lifecycle and recovery entry points are `mhi_pci_probe()`, `mhi_pci_remove()`, `mhi_pci_shutdown()`, `mhi_pci_recovery_work()`, `health_check()`, and the PCI AER callbacks in `mhi_pci_err_handler`.
- PM-specific hooks include `mhi_pci_runtime_suspend()`, `mhi_pci_runtime_resume()`, `mhi_pci_suspend()`, `mhi_pci_resume()`, `mhi_pci_freeze()`, and `mhi_pci_restore()`.

## Control Flow
- `mhi_pci_probe()` selects the right config table for PF/VF variants, initializes the embedded `mhi_controller`, maps BAR space, chooses a DMA mask, allocates MSI/MSI-X vectors, registers the controller with the generic MHI core, prepares controller memory, and kicks off `mhi_async_power_up()`.
- Once started, PF devices arm a periodic `health_check()` timer; if config space reads fail, recovery is punted to `mhi_pci_recovery_work()` on `system_long_wq`.
- Recovery forbids runtime PM, powers the MHI core down if it had started, restores cached PCI state, re-prepares generic MHI resources, and then attempts synchronous power-up; if the endpoint is still bad it falls back to `pci_try_reset_function()`.
- Runtime suspend disables the health timer, asks the generic PM layer to enter `M3` when the device is in AMSS/mission mode, then disables the PCI device and enables wake-from-D3. Runtime resume reverses that sequence and triggers asynchronous recovery if the device likely lost power.
- AER reset/slot-reset hooks tear the generic controller down before reset and rebuild it after PCI core recovery, while `mhi_pci_remove()` performs a graceful power-down, optional SoC reset on removal, and controller unregister.

## Dependencies
- Depends on the generic MHI host APIs exported from `init.c`, `main.c`, and `pm.c`.
- Uses PCI managed resource helpers (`pcim_*`), MSI/MSI-X allocation, runtime PM, autosuspend, AER, SR-IOV helpers, timers, and workqueues.
- Firmware naming, optional EDL support, and per-device topology behavior are encoded in the static info tables in this file.

## Integration Points
- This is the main bridge from a real transport to the generic `mhi` bus: it fills `struct mhi_controller` callbacks and static topology tables, then hands control to the shared host core.
- Modem/client drivers do not bind here directly; they bind later to child MHI channel devices created by the generic core after EE transitions.
- Platform PM and PCI reset flows are tightly integrated with generic MHI PM helpers such as `mhi_pm_suspend()`, `mhi_pm_resume()`, `mhi_sync_power_up()`, and `mhi_power_down()`.

## Risks
- `mhi_pci_get_irqs()` mutates the selected controller config in-place when only one IRQ vector is available, so shared configuration objects must tolerate that fallback behavior.
- Recovery spans PCI state, generic MHI state, timers, and asynchronous work. Ordering mistakes can leave stale status bits set, lose wakeups, or restart with half-torn-down controller state.
- PM behavior varies by endpoint flags such as `sideband_wake`, `no_m3`, PF/VF DMA width, and `reset_on_remove`; the combinatorial surface is large and easy to regress.

## Test/Build Signals
- Good bring-up signals include successful PCI BAR mapping, MSI vector allocation, controller registration, `MHI PCI device found: ...` logs, and the generic MHI controller reaching mission mode.
- Runtime health/recovery paths emit explicit warnings like `firmware crashed`, `device recovery started`, `Device died`, and `PCI error detected`.
- PM validation should cover autosuspend into `M3`, runtime resume, hibernation `freeze`/`restore`, single-vector IRQ fallback, and forced recovery after synthetic AER or config-space failure.
