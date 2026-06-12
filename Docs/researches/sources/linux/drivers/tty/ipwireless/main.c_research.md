# Research: sources/linux/drivers/tty/ipwireless/main.c

## Purpose

`main.c` is the PCMCIA-facing module entry point for the IPWireless 3G PC Card driver. It matches supported cards, allocates the per-card `struct ipw_dev`, requests PCMCIA I/O and memory resources, wires the hardware, network, and tty layers together, and tears everything down on device removal or module unload.

## Important APIs/Data Structures

- `ipw_ids` is the PCMCIA device ID table for manufacturer/card pairs `0x02f2:0x0100` and `0x02f2:0x0200`.
- Module parameters exported from this file are `ipwireless_debug`, `ipwireless_loopback`, and `ipwireless_out_queue`; other IPWireless files use them for logging, raw RAS tty exposure, and PPP transmit queue depth.
- `struct ipw_dev` is defined in `main.h` and stores the `pcmcia_device`, mapped attribute/common memory, hardware object, network object, tty object, and deferred reboot work.
- The PCMCIA callbacks are `ipwireless_attach()` and `ipwireless_detach()`, installed in `struct pcmcia_driver me`.
- `config_ipwireless()` is the main orchestration routine after Card Services has selected a configuration.

## Control Flow

Module initialization calls `ipwireless_tty_init()` before registering the PCMCIA driver. A matching card invokes `ipwireless_attach()`, which allocates `struct ipw_dev`, creates the hardware abstraction, stores it in `link->priv`, and calls `config_ipwireless()`.

`config_ipwireless()` enables automatic I/O and memory setup, runs `pcmcia_loop_config()` with `ipwireless_probe()`, initializes reboot work, initializes v1 hardware with the mapped I/O resources and reboot callback, requests the IRQ, creates the network layer, creates tty devices, initializes v2/v3 hardware, and finally calls `pcmcia_enable_device()`. The delayed device enable is intentional because enabling the PCMCIA configuration enables interrupts, and the upper layers must already be ready.

`ipwireless_probe()` requests the I/O window, common memory window, and attribute memory window. It maps both memory windows with `ioremap()`, requests matching regions, detects V2/V3 cards from the common-memory resource size, and unwinds partial setup through labeled exits.

Removal calls `ipwireless_detach()`, which releases PCMCIA resources via `release_ipwireless()`, then frees tty, network, hardware, and `struct ipw_dev`. Module exit unregisters the PCMCIA driver and tty driver.

## Dependencies

- Linux PCMCIA core: `pcmcia_loop_config()`, resource windows, card enable/disable, IRQ registration, and reset.
- IPWireless internal headers: `hardware.h`, `network.h`, `tty.h`, and `main.h`.
- Kernel resource and I/O APIs: `request_region()`, `request_mem_region()`, `ioremap()`, `iounmap()`.
- Workqueue API for reboot callbacks triggered from the hardware layer.

## Integration Points

- Calls `ipwireless_init_hardware_v1()` with physical I/O port, attribute memory, common memory, card revision flag, and reboot callback.
- Registers `ipwireless_interrupt` as the PCMCIA IRQ handler from the hardware layer.
- Creates the network layer with `ipwireless_network_create()` and tty layer with `ipwireless_tty_create()`.
- The reboot callback from lower hardware code schedules `signalled_reboot_work()`, which resets the PCMCIA socket in process context.

## Risks

- Error handling in `config_ipwireless()` returns `-1` instead of preserving concrete lower-layer error codes after some failures.
- TTY creation failure after network creation relies on the later `ipwireless_detach()` path from attach failure; detach must remain tolerant of partially initialized objects.
- PCMCIA resource ordering is delicate: interrupts are deliberately enabled last, so moving `pcmcia_enable_device()` earlier could race uninitialized network/tty state.
- Resource cleanup is split between `ipwireless_probe()` failure labels, `config_ipwireless()` failure cleanup, and `release_ipwireless()`, so future changes must avoid double releasing or leaking mapped windows.

## Test/Build Signals

- Build coverage needs `CONFIG_PCMCIA` and this driver enabled under the tty/PCMCIA tree.
- Expected runtime signals include module parameter registration, PCMCIA match through `MODULE_DEVICE_TABLE(pcmcia, ipw_ids)`, and info logs for card type, I/O port, IRQ, and mapped memory.
- Functional smoke signals are successful creation of ttyIPWp devices and PPP/network operation after `pcmcia_enable_device()`.
