# Research: sources/linux/drivers/staging/nvec/nvec.c

## Purpose
Implements the Tegra NVEC parent MFD and EC transport. It configures the Tegra I2C controller in slave mode, exchanges EC messages, dispatches received events to child drivers, and creates NVEC child platform devices.

## Important APIs/Data Structures
`struct nvec_chip` holds MMIO, IRQ, clock/reset, request GPIO, message pool, TX/RX queues, work items, notifier chain, and sync-write state. Public APIs are `nvec_write_async()`, `nvec_write_sync()`, `nvec_register_notifier()`, `nvec_unregister_notifier()`, and `nvec_msg_free()`. `nvec_devices[]` creates keyboard, mouse, two power supplies, and PAZ00 LED cells.

## Control Flow
Probe reads `slave-addr`, maps registers, gets IRQ/clock/reset/GPIO resources, initializes queues and workers, requests the IRQ with `IRQF_NO_AUTOEN`, initializes I2C slave mode, enables global events, registers a status notifier, installs `pm_power_off`, queries firmware, adds MFD children, and enables lid/power events. TX work pulls queued messages, lowers the request GPIO, and waits for transfer completion. The interrupt handler runs a finite state machine for EC reads/writes. RX work either completes a matching synchronous request or calls the notifier chain.

## Dependencies
Depends on Tegra I2C registers, GPIO descriptors, clocks, reset controls, IRQs, workqueues, completions, MFD core, DT binding `nvidia,nvec`, and Linux notifier chains.

## Integration Points
Child drivers obtain the parent `nvec_chip` from `pdev->dev.parent`. System poweroff routes through `nvec_power_off()`. PM suspend/resume disables/reinitializes slave mode and global events.

## Risks
The transfer protocol is timing-sensitive and contains AP20 delay workarounds. Message-pool exhaustion can block RX progress. Synchronous writes use a two-byte matching heuristic and a fixed two-second timeout. `pm_power_off` is cleared unconditionally on remove. Child cells are added even if firmware query fails.

## Test/Build Signals
Boot should log EC firmware version, add child devices, receive lid/power events, and support keyboard/mouse/power child probes. Suspend/resume should complete without EC transfer timeouts, and module removal should cancel RX/TX work without stale notifier callbacks.
