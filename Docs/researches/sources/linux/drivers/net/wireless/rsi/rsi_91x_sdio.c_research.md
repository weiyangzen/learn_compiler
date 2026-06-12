# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_sdio.c

## Purpose
`rsi_91x_sdio.c` is the SDIO bus driver for RSI 91x devices. It registers the SDIO driver, probes/removes cards, initializes SDIO function state, installs host-interface operations, handles interrupts, performs reset/reinit paths, and implements suspend/resume/hibernate power-management hooks.

## Important APIs/data structures
- Module parameter `dev_oper_mode` selects the RSI operating mode passed to `rsi_91x_init()`.
- `rsi_driver` is the `struct sdio_driver` with probe, remove, ID table, and PM operations.
- `rsi_dev_table` matches supported RSI SDIO vendor/device IDs.
- `sdio_host_intf_ops` provides the common HAL with SDIO implementations for packet write, register access, master access MS word, firmware block writes, device reinit, and TA reset.
- `rsi_probe()` allocates common RSI state, initializes SDIO interface state, starts the SDIO RX thread, loads firmware, enables interrupts, and sets driver data.
- `rsi_disconnect()` reverses probe by stopping rfkill/mac80211/coex/RX paths, disabling interrupts, resetting the card, deinitializing SDIO state, and common deinit.
- Reset and recovery helpers include `rsi_reset_card()`, `rsi_reset_chip()`, `rsi_sdio_reinit_device()`, and `rsi_sdio_ta_reset()`.
- PM helpers include `rsi_suspend()`, `rsi_resume()`, `rsi_freeze()`, `rsi_thaw()`, `rsi_restore()`, `rsi_shutdown()`, `rsi_sdio_disable_interrupts()`, `rsi_sdio_enable_interrupts()`, and `rsi_set_sdio_pm_caps()`.

## Control flow
The kernel SDIO core invokes `rsi_probe()` for a matching function. Probe calls the common `rsi_91x_init()`, initializes SDIO private state, configures clock/block length/card setup, assigns `adapter->rsi_host_intf = RSI_HOST_INTF_SDIO`, installs `sdio_host_intf_ops`, assigns queue-status and timeout hooks from the SDIO ops file, starts the RX thread, requests or loads firmware through `rsi_hal_device_init()`, and enables SDIO interrupts. Once firmware signals MAC readiness through management state, mac80211 attachment occurs via the common management path.

Interrupt handling starts at `rsi_handle_interrupt()`, which is registered with the SDIO core and wakes the RX thread or handles pending card interrupt bits. The lower-level RX and register operations are implemented mostly in `rsi_91x_sdio_ops.c`; this file owns the SDIO function claim/release, clock/block configuration, interrupt enable/disable, reset, and lifecycle decisions.

Reset paths write SDIO and device registers in a model-specific sequence. `rsi_reset_card()` and `rsi_reset_chip()` bring hardware into a known state for disconnect or shutdown. `rsi_sdio_reinit_device()` and `rsi_sdio_ta_reset()` provide host-interface callbacks used by HAL or hibernate recovery to reset ThreadArch/firmware state and reestablish SDIO settings.

Power management distinguishes normal suspend/resume from hibernation freeze/thaw/restore. Suspend configures WoWLAN when available and disables host interrupts as needed. Resume re-enables interrupts and restores device state. Freeze can prepare hibernate by stopping MAC operations and marking `hibernate_resume`; thaw/restore paths recover interrupt state and may force full MAC reinitialization.

## Dependencies
- Linux SDIO/MMC APIs: `sdio_claim_host()`, `sdio_release_host()`, function enable/disable, block size, claims IRQ, CCCR/FBR access, and PM capabilities.
- Common RSI core from `rsi_91x_main.c`, management/HAL initialization, and mac80211 detach/rfkill helpers.
- SDIO register and operation declarations from `rsi_sdio.h` and implementation helpers in `rsi_91x_sdio_ops.c`.
- Firmware loading and reset constants from `rsi_hal.h`.
- Optional coexistence and Bluetooth detach paths under `CONFIG_RSI_COEX`.

## Integration points
- Registers as the SDIO transport module and is the entry point for hardware discovery on SDIO systems.
- Installs SDIO-specific `struct rsi_host_intf_ops` into `adapter->host_intf_ops`, which the HAL and TX path use without transport-specific knowledge.
- Creates the SDIO RX thread in the transport-private object; the thread calls common `rsi_read_pkt()`.
- Calls common `rsi_91x_deinit()` only after transport interrupts/RX and mac80211 resources are shut down.

## Risks
- SDIO host claiming and interrupt enable/disable must be balanced across probe, remove, suspend, hibernate, and error paths.
- Reset sequences are hardware-model sensitive; wrong 9113/9116 handling can leave firmware wedged or watchdogs active.
- PM flows interact with WoWLAN, mac80211 resume return values, and `hibernate_resume`; mismatched state can force unnecessary full reconnects or miss wake events.
- Probe error unwinding crosses common, transport, firmware, and interrupt resources; missing cleanup can leak kthreads or leave IRQs registered.
- Register access functions must handle SDIO function errors and card removal without sleeping in invalid contexts.

## Test/build signals
- Build signals include successful compilation against current SDIO PM callback signatures and matching `MODULE_DEVICE_TABLE(sdio, ...)`.
- Probe success signals: SDIO function enabled, block size set, RX thread running, firmware loaded or already running, interrupts enabled, and management FSM progressing.
- Runtime signals: interrupts wake RX processing, TX writes go through SDIO host ops, queue-status checks unblock TX, suspend/resume preserves or restores connectivity.
- Teardown signals: IRQ disabled/freed, RX thread killed, card reset, mac80211 detached, common state freed, and no SDIO host-claim warnings.
