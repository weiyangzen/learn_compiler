# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/trans-gen2.c

## Purpose

This file implements gen2-specific PCIe transport lifecycle operations for Intel `iwlwifi`: basic APM init/stop, firmware reset handshake, gen2 NIC init, firmware start/kick through context-info, firmware-alive handling, LTR/IML boot workarounds, TOP reset retry, and op-mode leave behavior.

## Important APIs/Data Structures

- `iwl_pcie_gen2_apm_init()` enables low-level device functionality, configures PCIe/APM bits, activates the NIC, and sets `STATUS_DEVICE_ENABLED`.
- `iwl_trans_pcie_gen2_start_fw()` is the main gen2 firmware start entry. It prepares hardware, handles RF-kill, initializes NIC/RX/TX queues, allocates context-info, kicks ROM/firmware, handles TOP reset, and rechecks RF-kill.
- `_iwl_trans_pcie_gen2_stop_device()` and `iwl_trans_pcie_gen2_stop_device()` quiesce interrupts, queues, RX DMA, context-info/paging, APM, and RF-kill state.
- `iwl_trans_pcie_gen2_fw_alive()` resets ICT, clears TX queue bitmaps, frees no-longer-needed context info, enables interrupts, checks RF-kill, records RF name, and reads BZ URM step state.
- `_iwl_trans_pcie_fw_reset_handshake()` coordinates firmware reset ACKs through `fw_reset_waitq` and device-family-specific doorbell/NMI registers.
- `iwl_pcie_set_ltr()` and `iwl_pcie_spin_for_iml()` implement boot-time LTR and IML workarounds.
- Key state is held in `struct iwl_trans_pcie`: `mutex`, `is_down`, `opmode_down`, `fw_reset_state`, `fw_reset_waitq`, context-info pointers, queue state, `rf_name`, and interrupt flags.

## Control Flow

Gen2 firmware startup begins in `iwl_trans_pcie_gen2_start_fw()` under `trans_pcie->mutex`. It prepares the card with `iwl_pcie_prepare_card_hw()`, enables then disables RF-kill interrupts to synchronize possible handlers, checks RF-kill, rejects startup if the transport is down, clears RF-kill command-blocked handshake bits, and calls `iwl_pcie_gen2_nic_init()`.

`iwl_pcie_gen2_nic_init()` wraps APM init under `irq_lock`, lets op mode configure the NIC, initializes software RX queues through `iwl_pcie_gen2_rx_init()`, initializes the command TX queue through `iwl_txq_gen2_init()`, and enables shadow registers.

After NIC init, startup allocates context-info v2 for AX210+ or older context-info for pre-AX210 gen2 devices, kicks firmware/ROM with `iwl_pcie_ctxt_info_v2_kick()` or CPU run registers, applies LTR setup, optionally spins on IML completion, and handles TOP reset retry if `trans->do_top_reset` was set. TOP reset success restarts hardware with `_iwl_trans_pcie_start_hw()`, clears scratch flags, and loops back to restart firmware cleanly.

Firmware-alive handling calls `iwl_pcie_reset_ict()`, clears TX queue stopped/used bitmaps, frees context-info except paging still used by firmware, enables interrupts, checks RF-kill under the transport mutex, records RF name through `iwl_pcie_get_rf_name()`, and sets `trans->step_urm` on BZ.

Stopping calls `_iwl_trans_pcie_gen2_stop_device()` under the mutex. It can first perform a firmware reset handshake if firmware had started and reset handshake is configured. It then disables interrupts and ICT, synchronizes IRQ/NAPI, frees gen2 TX queues, stops RX DMA, frees paging/context-info, stops APM, retakes ownership by SW reset, reconfigures MSI-X IVAR for RF-kill wakeups, clears status bits, and enables RF-kill interrupt only.

## Dependencies

This file depends on lower-level transport helpers implemented in `trans.c` and other PCIe modules: card preparation, NIC activation, MSI-X configuration, RF-kill checks, interrupt enable/disable, RX init/stop/NAPI sync, gen2 TX queue init/free, context-info allocation/free/kick, paging cleanup, and op-mode callbacks. It uses device-family conditionals from `trans->mac_cfg` for 22000, AX210, BZ, and SC behavior.

## Integration Points

- Called by the generic transport operation table for gen2 start/stop/fw-alive/op-mode-leave flows.
- Coordinates with `rx.c` by deferring RFH RX restock until firmware alive and stopping RX DMA during shutdown.
- Coordinates with `tx-gen2.c` by initializing/freeing the command queue and clearing TX queue bitmaps on firmware alive.
- Uses op-mode hooks `iwl_op_mode_nic_config()`, `iwl_op_mode_nic_error()`, `iwl_op_mode_dump_error()`, and time points for host device disable.
- Shares reset state with interrupt handlers in `rx.c`, which wake `fw_reset_waitq` when reset-done or error interrupts arrive.

## Risks

- Firmware start has multiple family-specific branches; using the wrong doorbell, context-info version, or CPU run register will prevent firmware boot.
- TOP reset retry mutates global transport state and recursively restarts hardware; stale scratch flags or missed waitqueue wakeups can wedge startup.
- Stop order matters because APM stop prevents later peripheral access while pending interrupts may still exist.
- The IML/LTR workaround intentionally does not fail immediately on timeout, so actual failure may surface later as alive timeout or firmware error.
- RF-kill state is sampled before and after firmware load because interrupts are masked during portions of startup; missing this can report the wrong user-visible radio state.
- Firmware reset handshake timeout can trigger dumps and op-mode errors, so callers must distinguish dead firmware from slow reset ACK.

## Test/Build Signals

- Build should include gen2 device configurations and context-info v1/v2 code paths.
- Runtime success signals are firmware alive, interrupt enablement after alive, RF name detection logs, stable RF-kill handling, and no reset-handshake timeout.
- Failure signals include `Exit HW not ready`, `Unable to init nic`, TOP reset timeout/failure, IML polling timeout followed by alive failure, and `Can't start_fw since the HW hasn't been started`.
- Power-management and reset tests should exercise stop-device, op-mode-leave, TOP reset, firmware reset handshake, RF-kill during start/stop, and AX210/BZ-specific paths.
