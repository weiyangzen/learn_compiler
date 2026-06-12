# Research: sources/linux/drivers/pci/pci-bridge-emul.h

## Purpose

This header defines the public interface for emulating a PCI-to-PCI bridge configuration space in controller drivers that do not have a real hardware root port.

## Important APIs/Data Structures

- `struct pci_bridge_emul_conf` mirrors the standard PCI bridge header layout.
- `struct pci_bridge_emul_pcie_conf` mirrors the PCIe capability layout used by the emulator.
- `struct pci_bridge_emul_ops` lets controller drivers override reads and observe writes for base, PCIe capability, and extended config spaces.
- `struct pci_bridge_emul` contains the emulated config spaces, behavior tables, callback pointer, private data, capability offsets, and subsystem IDs.
- Flags `PCI_BRIDGE_EMUL_NO_PREFMEM_FORWARD` and `PCI_BRIDGE_EMUL_NO_IO_FORWARD` disable forwarding windows in the emulated behavior.
- `pci_bridge_emul_init()`, `pci_bridge_emul_cleanup()`, `pci_bridge_emul_conf_read()`, and `pci_bridge_emul_conf_write()` are the external API.

## Control Flow

Controller drivers initialize the structure with identity fields, optional PCIe/subsystem capability state, callbacks, and flags. They then route config reads and writes for the fake bridge through the emulator. Cleanup frees behavior tables allocated during initialization.

## Dependencies

The header depends on kernel integer types, PCI register layout expectations, and the implementation in `pci-bridge-emul.c`. Consumers are PCI controller drivers.

## Integration Points

Host controller drivers include this header when they need a synthetic root port visible to generic PCI enumeration. The emulator lets generic PCI code interact with a bridge-like config space while hardware-specific callbacks synchronize selected registers to the controller.

## Risks

The struct layouts must match PCI config-space offsets expected by the implementation. Callback implementations must handle register offsets in the same coordinate space used by the emulator. Incorrect capability start offsets can produce invalid capability chains.

## Test/Build Signals

- Build signal: controller drivers compile against this API and link exported emulator functions.
- Config-space signal: generic PCI enumeration can read bridge header and optional PCIe capability fields.
- Write signal: callbacks receive old/new/mask values when software changes emulated registers.
