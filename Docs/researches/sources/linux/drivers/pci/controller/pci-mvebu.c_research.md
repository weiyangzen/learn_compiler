# Research: sources/linux/drivers/pci/controller/pci-mvebu.c

## Purpose

`pci-mvebu.c` is the Marvell EBU PCIe controller driver for Armada 370, Armada XP, Dove, and Kirkwood SoCs. It presents multiple hardware PCIe interfaces as a virtual bus 0 with emulated PCI-to-PCI bridge devices, configures controller windows and MBus address decoding, supports downstream config access, handles legacy INTx interrupts, and manages power, reset, suspend, resume, and removal.

The hardware root port config space is non-compliant, so the driver uses the shared PCI bridge emulation layer for root-port config access while using hardware config cycles for children behind each port.

## Important APIs and Data Structures

- Register macros describe device ID, command, class/revision, BAR/window registers, config address/data registers, interrupt cause/unmask bits, link/control/status registers, slot power limit, root status, and debug reset fields.
- `struct mvebu_pcie` is the controller-wide state: platform device, array of ports, I/O and memory apertures, and port count.
- `struct mvebu_pcie_port` is per-port state: MMIO base, port/lane identity, x4 flag, devfn on virtual bus 0, MBus target/attribute values, clock, reset GPIO, bridge emulation state, DT node, current MEM/I/O windows, saved status, register resource, slot power limit, INTx IRQ domain and lock, and chained IRQ line.
- `struct mvebu_pcie_window` tracks currently programmed MBus decode windows.
- `mvebu_pcie_ops` handles virtual bus 0 root-port config access through `pci_bridge_emul_conf_read()` and `pci_bridge_emul_conf_write()`.
- `mvebu_pcie_child_ops` handles downstream config cycles through `PCIE_CONF_ADDR_OFF` and `PCIE_CONF_DATA_OFF`.
- `mvebu_pci_bridge_emul_ops` maps emulated bridge reads/writes to a mix of hardware registers and emulated config buffers.
- `intx_irq_chip` and `mvebu_pcie_intx_irq_domain_ops` implement per-port legacy INTx domains.

## Control Flow

Probe starts in `mvebu_pcie_probe()`. It allocates a host bridge, parses and requests global PCI MEM/I/O apertures from MBus helpers, allocates an array of ports from available DT children, and calls `mvebu_pcie_parse_port()` for each child. Per-port parsing validates `marvell,pcie-port`, lane, `num-lanes`, BDF, MEM and optional I/O target/attribute encodings, optional `intx` IRQ, optional reset GPIO, slot power limit, and clock.

For each parsed port, probe powers it up with `mvebu_pcie_powerup()`, maps registers, initializes PCI bridge emulation with `mvebu_pci_bridge_emul_init()`, creates an INTx IRQ domain and chained handler if an `intx` interrupt exists, programs controller hardware with `mvebu_pcie_setup_hw()`, and sets the local device number to 1 and bus number to 0 to support the driver's virtual-bus topology.

`mvebu_pcie_setup_hw()` puts the controller in root-complex mode, programs PCIe maximum link width, disables command bits, fixes the root-port class code, configures BAR/window mappings to DRAM with `mvebu_pcie_setup_wins()`, configures Set_Slot_Power_Limit message generation when available, masks/clears interrupts, and optionally unmasks shared INTx interrupts for old DTs lacking an `intx` line.

Root-port config reads/writes use the bridge emulation callbacks. Base config accesses expose command, secondary bus number, and bridge reset state from hardware where needed. PCIe capability callbacks expose or sanitize device/link/slot/root registers. Extended capability callbacks expose AER-related registers. Writes update hardware command bits, window programming, local bus number, hot reset, PCIe link/device controls, slot power-limit enablement, root PME status clearing, and AER registers.

Window updates are driven by emulated bridge I/O and memory base/limit writes. `mvebu_pcie_handle_iobase_change()` and `mvebu_pcie_handle_membase_change()` compute desired CPU/bus windows from bridge config fields, then `mvebu_pcie_set_window()` removes old MBus windows and adds new split power-of-two windows with `mvebu_pcie_add_windows()`.

Downstream config access uses `mvebu_pcie_find_port()` to match a bus/devfn to the correct port. Reads and writes check link-up status, write the encoded config address, and access the config data register at the correct byte/word/dword offset.

INTx handling uses a per-port chained interrupt handler. `mvebu_pcie_irq_handler()` reads cause and unmask registers, computes active INTx bits, and dispatches them with `generic_handle_domain_irq()`. Per-INTx mask/unmask callbacks update `PCIE_INT_UNMASK_OFF` under a raw spinlock.

Remove stops and removes the root bus, disables command bits and interrupts on each active port, detaches chained handlers, removes IRQ domains, cleans bridge emulation, disables slot power-limit messaging, clears BAR/window programming, deletes MBus I/O/MEM windows, and powers down cards/clocks. Suspend stores `PCIE_STAT_OFF`; resume restores it and reruns hardware setup.

## Dependencies

The driver depends on platform/OF probing, OF PCI address and IRQ parsing, GPIO descriptors, clocks, chained IRQ handlers, IRQ domains, Marvell MBus APIs, PCI host bridge helpers, PCI bridge emulation (`../pci-bridge-emul.h`), and generic PCI core scan/resource allocation. It includes `../pci.h` for shared controller support.

## Integration Points

- Matches `marvell,armada-xp-pcie`, `marvell,armada-370-pcie`, `marvell,dove-pcie`, and `marvell,kirkwood-pcie`.
- Registers via `module_platform_driver(mvebu_pcie_driver)`.
- Calls `pci_host_probe()` with root config ops, child config ops, resource alignment callback, and IRQ mapping callback.
- Uses `pci_bridge_emul_init()` to make each hardware port appear as a standards-compatible PCI bridge on virtual bus 0.
- Uses Marvell MBus helpers for PCI MEM/I/O apertures and per-port decode windows.
- Integrates legacy INTx through DT child interrupt-controller nodes and `of_irq_parse_and_map_pci()` for downstream devices.

## Risks

- The virtual bus 0 topology is a compatibility model over multiple independent host bridges; bus-number and devfn routing are subtle and easy to break.
- Root ports are not accessed directly through hardware config space because their Type 0 config layout is non-compliant; bypassing bridge emulation would corrupt BAR/window registers.
- MBus windows require power-of-two splits and alignment. Non-power-of-two PCI BARs or bridge windows must be mapped carefully to avoid stale or overlapping decode windows.
- Old DTs without `intx` IRQs fall back to shared/unmask-all INTx behavior, which can increase interrupt load and loses per-line masking.
- Link-down ports return `PCIBIOS_DEVICE_NOT_FOUND`; enumeration behavior depends on reset timing, clock enablement, and endpoint readiness.
- Resource cleanup on partial per-port probe failures must keep clocks, GPIO reset, bridge emulation, IRQ domains, and mappings balanced.

## Test and Build Signals

- Build requires PCI, OF, platform, clock, GPIO, IRQ domain, chained IRQ, and Marvell MBus support.
- Probe logs and DT validation should confirm port/lane properties, BDF devfn, MEM target/attribute, optional I/O target/attribute, clock, and reset GPIO.
- Enumeration should show emulated root ports on bus 0 and downstream devices only when `mvebu_pcie_link_up()` succeeds.
- Resource tests should exercise bridge memory and I/O base/limit changes and verify MBus windows are added/removed correctly.
- INTx tests should cover both DTs with a named `intx` interrupt and fallback legacy behavior.
- Suspend/resume tests should verify `PCIE_STAT_OFF` restoration, hardware reinitialization, and continued downstream config/device access.
