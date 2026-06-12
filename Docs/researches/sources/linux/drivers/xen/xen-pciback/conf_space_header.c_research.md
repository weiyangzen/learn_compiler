# Research: sources/linux/drivers/xen/xen-pciback/conf_space_header.c

## Purpose
This file defines pciback virtual config-space handlers for the standard PCI header. It protects BARs, ROM BARs, vendor/device IDs, command bits, interrupt line/pin, and selected legacy header bytes.

## Important APIs and Data Structures
`struct pci_cmd_info` stores the virtualized command register value. `struct pci_bar_info` stores the exposed BAR value, length-probe value, and whether the guest is currently probing size. Field arrays `header_common`, `header_0`, and `header_1` define overlays for common, type-0, and bridge headers. `xen_pcibk_config_header_add_fields()` registers the appropriate fields for a device.

## Control Flow
Command init snapshots the real command register. Command reads combine guest-controllable bits with host-owned bits. Command writes enable/disable the PCI device, bus mastering, MWI, and optionally INTx through PCI core helpers, then optionally writes allowed guest bits in permissive mode. BAR/ROM handlers expose stable resource start and length-probe values, allow size probes and restoration of original values, and block arbitrary BAR relocation. Header registration installs common fields and then type-specific BAR/ROM fields based on `dev->hdr_type`.

## Dependencies
The file depends on Linux PCI resource and config helpers, pciback device data policy flags, and config-space registration callbacks from `conf_space.h`.

## Integration Points
It is called by `xen_pcibk_config_init_dev()` before capability and quirk registration. Guest driver-domain config accesses to protected standard header fields are intercepted by `conf_space.c` and routed here.

## Risks
Command register handling must balance guest expectations with host safety; enabling devices, bus mastering, MWI, and INTx has side effects. BAR virtualization must correctly handle 64-bit BAR high halves and disabled/unset resources. Unsupported header types fail device config initialization. The command field uses `bar_release()` as a generic `kfree()` release helper, which is intentional but easy to misread.

## Test and Build Signals
Build requires PCI and pciback config helpers. Runtime signals include guest BAR size probes returning correct lengths, arbitrary BAR writes being ignored, command writes toggling PCI core enable/master state safely, vendor/device reads matching the real device, and bridge devices using the type-1 ROM offset.
