# Research: sources/linux/arch/mips/pci/ops-bcm63xx.c

## Purpose
Implements low-level PCI, CardBus emulation, and PCIe configuration-space access for BCM63xx platforms.

## Important APIs/Data Structures
Exports three `struct pci_ops` instances: `bcm63xx_pci_ops`, `bcm63xx_cb_ops`, and `bcm63xx_pcie_ops`. Core helpers are `postprocess_read`, `preprocess_write`, `bcm63xx_setup_cfg_access`, `bcm63xx_do_cfg_read`, and `bcm63xx_do_cfg_write`. CardBus support centers on `fake_cb_bridge_regs`, which emulates a bridge config header at a fake root-bus slot.

## Control Flow
Legacy PCI accesses program the MPI config-selection register, then read or write through the I/O window and restore normal behavior. Root-bus accesses to the CardBus IDSEL are blocked and redirected to fake bridge emulation when `CONFIG_CARDBUS` is enabled. The CardBus path fabricates bridge configuration registers, proxies downstream slot-0 accesses onto the physical CardBus device, and uses `bcm63xx_fixup` to choose whether the single I/O window belongs to PCI or CardBus. PCIe accesses bypass the MPI path and directly read controller registers, with `bcm63xx_pcie_can_access` enforcing topology and link-up checks.

## Dependencies
Depends on BCM63xx-specific register helpers and constants from `pci-bcm63xx.h`, generic PCI resource iteration, and optional `CONFIG_CARDBUS`.

## Integration Points
This is the main config-space backend used by BCM63xx host-controller code. It also hooks into the PCI fixup framework via `DECLARE_PCI_FIXUP_ENABLE` for I/O-window arbitration and is coupled to PCIe link-status registers.

## Risks
The hardware exposes a single I/O window shared between PCI and CardBus, so the fixup’s arbitration logic is a correctness bottleneck. CardBus support is partially synthetic and depends on Linux probing behavior matching the emulated bridge model. The legacy path also uses fixed delays because the hardware lacks explicit completion signaling.

## Test/Build Signals
Good signals are successful config reads/writes on legacy PCI and PCIe buses, correct detection of absent devices, working CardBus enumeration when enabled, and error logging if both PCI and CardBus devices demand the sole I/O window.
