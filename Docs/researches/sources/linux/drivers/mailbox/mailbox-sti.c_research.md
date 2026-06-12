# Research: sources/linux/drivers/mailbox/mailbox-sti.c

## Purpose
`mailbox-sti.c` implements the STMicroelectronics STi mailbox controller for DT systems such as `st,stih407-mailbox`. It exposes a bounded pool of logical mailbox channels over hardware instances and channel numbers, supports TX by setting an interrupt bit, and supports RX when an IRQ resource is present.

## Important APIs/data structures
The main state is `struct sti_mbox_device`, which holds the MMIO base, `mbox_controller`, cached enabled bitmaps, device name, and spinlock. `struct sti_channel` is per allocated logical channel and records the selected hardware instance and channel. `struct sti_mbox_pdata` provides `num_inst` and `num_chan` limits. Mailbox callbacks are `sti_mbox_send_data`, `sti_mbox_startup_chan`, `sti_mbox_shutdown_chan`, `sti_mbox_tx_is_ready`, and `sti_mbox_xlate`.

## Control flow
Probe loads match data, maps registers, allocates `STI_MBOX_CHAN_MAX` channels, configures polling txdone, registers the mailbox controller, and optionally requests a threaded IRQ. Client phandles pass two cells, instance and channel. `sti_mbox_xlate()` verifies bounds, checks whether the physical channel is already assigned, and stores a new `sti_channel` in the first free mailbox slot. Startup clears and enables the channel. TX writes `BIT(channel)` to `STI_IRQ_SET_OFFSET`. Hard IRQ handling disables enabled channels that fired and wakes the thread; the thread calls `mbox_chan_received_data(chan, NULL)`, clears the interrupt, and re-enables the channel.

## Dependencies
The driver depends on the Linux mailbox controller framework, OF/platform probing, MMIO accessors, IRQ threading, and STi register layout constants. It uses `device_get_match_data()` to select the only in-file platform data.

## Integration points
It registers as a platform driver named `sti-mailbox`, uses `of_xlate` for two-cell mailbox specifiers, and integrates with mailbox clients through `mbox_chan_received_data()` and framework polling via `last_tx_done`.

## Risks
The driver caches enabled state separately from hardware, so missed synchronization around enable/disable paths could cause unexpected IRQ warnings. `MBOX_BASE(mdev, inst)` advances by four bytes per instance, so correctness relies on the unusual register layout encoded by the driver. RX data is only an event signal; clients needing payload data must obtain it elsewhere.

## Test/build signals
Useful signals are successful build of the mailbox driver, DT probe with valid `mbox-name` fallback, registration logs for TX-only versus TX/RX, successful two-cell phandle allocation, absence of spurious IRQ errors, and mailbox self-test or client traffic showing polled TX completion.
