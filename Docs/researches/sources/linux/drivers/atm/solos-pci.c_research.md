# Research: sources/linux/drivers/atm/solos-pci.c

## Purpose

`solos-pci.c` is the Linux ATM driver for the Solos multiport ADSL2+ PCI card. It owns PCI bring-up, FPGA register access, optional DMA-based data movement, firmware and flash upgrade control, per-port ATM device registration, CLI/parameter sysfs plumbing, and the interrupt/tasklet data path between the host and the FPGA.

## Important APIs And Data Structures

- `struct solos_card` is the core device state: mapped register windows, per-port ATM devices, TX/RX queues, DMA state, waitqueues, FPGA versioning, and flash characteristics.
- `struct pkt_hdr` is the on-wire FPGA packet header carrying payload size, VPI, VCI, and packet type.
- `struct solos_param` and the `param_queue` connect synchronous sysfs parameter requests with asynchronous FPGA command responses.
- Data-path functions include `fpga_queue()`, `fpga_tx()`, `solos_irq()`, and `solos_bh()`.
- ATM callbacks are `popen()`, `pclose()`, and `psend()` through `fpga_ops`.
- Management/sysfs functions include `solos_param_show()`, `solos_param_store()`, `console_show()`, `console_store()`, GPIO helpers, and the macro-expanded attribute groups from `solos-attrlist.c`.
- Upgrade and hardware-service helpers include `flash_upgrade()`, `process_status()`, `process_command()`, `find_vcc()`, `atm_init()`, and `atm_remove()`.

## Control Flow

1. `fpga_probe()` allocates `struct solos_card`, enables the PCI device, sets a 32-bit DMA mask, requests and maps the config/data BARs, optionally resets the FPGA, reads FPGA version/port count, selects DMA or MMIO buffering mode, initializes queues/locks/tasklet/IRQ, optionally performs flash upgrades, and registers ATM devices via `atm_init()`.
2. `atm_init()` creates one `atm_dev` per hardware port, registers the console file and `parameters` sysfs group, initializes ATM capability fields, and queues an initial `PKT_STATUS` request.
3. Outbound ATM PDUs flow through `psend()`, which prepends `struct pkt_hdr` and enqueues the skb with `fpga_queue()`. `fpga_tx()` then either copies data to MMIO buffers or maps it for DMA and kicks the FPGA.
4. Interrupts are minimal: `solos_irq()` clears the device IRQ and either schedules the tasklet for normal runtime traffic or wakes firmware-upgrade waiters.
5. `solos_bh()` is the real RX/TX completion engine. It drains completed RX buffers, demultiplexes packets into ATM data, status packets, CLI replies, or parameter-command replies, replenishes DMA RX buffers, and acknowledges RX completion bits.
6. Sysfs parameter reads/writes use `solos_param_show()` and `solos_param_store()` to send `PKT_COMMAND` packets tagged with the caller's PID, then wait on `param_wq` until `process_command()` matches the reply in tasklet context.
7. Removal through `fpga_remove()` disables IRQs, resets the FPGA, removes sysfs groups and ATM devices, kills the tasklet, unmaps DMA and BAR resources, and frees the card state.

## Dependencies

- Depends on PCI, ATM core (`atmdev`), sk_buff infrastructure, firmware loader, sysfs/device model, and tasklet/IRQ primitives.
- Uses firmware files declared by `MODULE_FIRMWARE`, matching the upgrade paths in `flash_upgrade()`.
- Includes `solos-attrlist.c` twice to synthesize per-port parameter sysfs attributes.

## Integration Points

- Integrates with the ATM subsystem by registering one `atm_dev` per Solos port and exposing traffic via `open`, `close`, and `send`.
- Integrates with userspace through two sysfs surfaces: `parameters/` for DSL state/configuration and `gpio/` for newer FPGA boards.
- The PCI probe path also acts as the hardware management entry point for firmware/FPGA upgrades via module parameters.

## Risks

- The driver mixes control plane, firmware update, DMA/MMIO data plane, and ATM registration in one file, so cross-cutting regressions are plausible.
- Synchronous sysfs command handling depends on PID-tagged replies and waitqueues; a missed wakeup or malformed reply can stall userspace operations.
- DMA mode requires correct alignment and bounce-buffer handling, and the code explicitly notes MMIO fallback does not work on newer DMA-capable FPGAs.
- The tasklet is the concurrency hub for RX, TX completion, parameter replies, and CLI output; queue/lock mistakes can corrupt traffic or leak skbs.

## Test/Build Signals

- Built when `CONFIG_ATM_SOLOS` is enabled.
- High-value runtime signals include successful PCI probe, ATM device registration per port, status-packet processing, working TX/RX in DMA mode, and sysfs parameter round-trips.
- Flash-upgrade paths and GPIO sysfs only apply on certain FPGA versions, so meaningful coverage needs more than one board/firmware generation.
