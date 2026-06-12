# Research: sources/linux/drivers/pci/rebar.c

## Purpose

`rebar.c` implements PCIe Resizable BAR support for the PCI core. It discovers the Resizable BAR extended capability, converts between PCIe encoded BAR sizes and byte sizes, queries supported/current sizes, writes new BAR sizes, restores hardware state from resource sizes, and coordinates full resource reassignment when a BAR is resized.

The file handles both ordinary device BARs and SR-IOV VF BAR resources where the resizable BAR capability is exposed through VF-specific helpers.

## Important APIs/Data Structures

- `PCI_REBAR_MIN_SIZE`: minimum encoded Resizable BAR size, fixed at 1 MiB.
- `pci_rebar_bytes_to_size(u64 bytes)`: rounds a byte count to a power of two and returns the PCIe encoded size value.
- `pci_rebar_size_to_bytes(int size)`: converts an encoded size back to `resource_size_t` bytes.
- `pci_rebar_init(struct pci_dev *pdev)`: stores the Resizable BAR extended capability offset in `pdev->rebar_cap`.
- `pci_rebar_get_possible_sizes(struct pci_dev *pdev, int bar)`: returns a bitmask where bit 0 is 1 MiB and bit 31 is 128 TiB.
- `pci_rebar_size_supported(struct pci_dev *pdev, int bar, int size)`: validates an encoded size against the BAR's supported-size mask.
- `pci_rebar_get_max_size(struct pci_dev *pdev, int bar)`: returns the highest supported encoded size.
- `pci_rebar_get_current_size(struct pci_dev *pdev, int bar)`: reads the current encoded size from `PCI_REBAR_CTRL`.
- `pci_rebar_set_size(struct pci_dev *pdev, int bar, int size)`: writes `PCI_REBAR_CTRL_BAR_SIZE` and updates SR-IOV bookkeeping for VF BARs.
- `pci_restore_rebar_state(struct pci_dev *pdev)`: rebuilds ReBAR control register sizes from current `struct resource` sizes.
- `pci_resize_resource_set_size(struct pci_dev *dev, int resno, int size)`: adjusts the kernel resource length for a ReBAR size, multiplying VF BAR size by total VFs.
- `pci_resize_resource(struct pci_dev *dev, int resno, int size, int exclude_bars)`: public resize operation that validates policy and calls resource-release/reassignment machinery.

Important data structures are `struct pci_dev`, `struct resource`, `struct pci_host_bridge`, and PCI config-space fields under `PCI_REBAR_CAP` and `PCI_REBAR_CTRL`.

## Control Flow

Initialization calls `pci_rebar_init()`, which finds `PCI_EXT_CAP_ID_REBAR` and caches the offset. Most query/update operations first call the private `pci_rebar_find_pos()`. That helper chooses the normal capability offset or the SR-IOV VF ReBAR capability, reads the number of BAR control blocks, walks each 8-byte ReBAR entry, compares `PCI_REBAR_CTRL_BAR_IDX`, and returns the matching control-register position or a negative error.

Size queries then read either `PCI_REBAR_CAP` for supported size bits or `PCI_REBAR_CTRL` for current size. `pci_rebar_get_possible_sizes()` includes a specific ATI Sapphire RX 5600 XT BAR0 correction that rewrites an invalid `0x700` capability mask to `0x3f00`.

`pci_rebar_set_size()` directly updates the hardware control register. For IOV resources, it also updates VF resource state through `pci_iov_resource_set_size()`.

`pci_resize_resource()` is the higher-level safe resize entry point. It rejects systems where the host bridge preserves firmware assignment, refuses resizing while memory decoding is enabled, verifies the target size is supported, and delegates to `pci_do_resource_release_and_resize()` so bridge windows and BAR assignments can be released, resized, reassigned, and restored on failure.

## Dependencies

The file depends on PCI core helpers and config accessors from `<linux/pci.h>` and `"pci.h"`, bitfield helpers, power-of-two/log2 helpers, resource APIs, and size constants. It also depends on SR-IOV helpers such as `pci_resource_is_iov()`, `pci_iov_vf_rebar_cap()`, `pci_resource_num_to_vf_bar()`, `pci_iov_resource_set_size()`, `pci_iov_is_memory_decoding_enabled()`, and `pci_sriov_get_totalvfs()`.

`pci_resize_resource()` depends on host bridge policy from `pci_find_host_bridge()` and the shared resource reassignment implementation `pci_do_resource_release_and_resize()`.

## Integration Points

This file is used by PCI enumeration and driver/runtime code that wants to inspect or change BAR aperture sizes. Exported symbols make conversion, query, and resize helpers available beyond this compilation unit. It integrates with SR-IOV because VF BAR resizing must account for total VF count and uses different capability locations. It integrates with PCI resource assignment because a changed BAR size can require releasing and reallocating bridge windows.

The restore path is relevant to suspend/resume and reset flows where hardware ReBAR control registers must be synchronized with kernel resource state.

## Risks

Changing a BAR size while memory decoding is enabled can cause live address decode conflicts, which is why `pci_resize_resource()` returns `-EBUSY` in that state. Incorrect size conversion or unsupported-size acceptance would corrupt resource accounting and bridge-window assignment. SR-IOV is riskier because a VF BAR resource represents the aggregate of all VFs, so missing the total-VF multiplier would under-size resources.

Firmware-preserved configurations are intentionally rejected; bypassing that could break platforms that require firmware BAR/window assignment. The hardware quirk for the ATI device is precise and should not be generalized without proof.

## Test/Build Signals

Build signals are clean compilation with PCI, PCIe extended capability, and SR-IOV configurations. Runtime signals include correct `lspci -vv` ReBAR capability reporting, successful `pci_rebar_get_possible_sizes()` masks, successful resize only when memory decoding is disabled, stable bridge-window reassignment, and restoration of the original resource layout on resize failure.

Useful validation scenarios include ordinary BAR resizing, VF BAR resizing with multiple VFs, suspend/resume or reset followed by `pci_restore_rebar_state()`, firmware-preserve hosts returning `-ENOTSUPP`, and unsupported target sizes returning `-EINVAL`.
