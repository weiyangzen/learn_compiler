# Research: sources/linux/arch/x86/xen/platform-pci-unplug.c

## Purpose
Controls the Xen platform PCI unplug protocol used mainly by HVM/PVHVM guests to remove conflicting emulated disks/NICs when Xen PV frontend drivers are available.

## Important APIs/Data Structures
- Global state `xen_platform_pci_unplug` and `xen_emul_unplug`.
- `check_platform_magic()`: validates the Xen platform PCI I/O protocol and host blacklist state.
- Exported policy helpers `xen_has_pv_devices()`, `xen_has_pv_nic_devices()`, `xen_has_pv_disk_devices()`, and `xen_has_pv_and_legacy_disk_devices()`.
- `xen_unplug_emulated_devices()`: selects defaults and triggers actual unplug via Xen I/O ports.
- `parse_xen_emul_unplug()`: early boot parameter parser.

## Control Flow
During HVM guest initialization, `xen_unplug_emulated_devices()` exits immediately for PVH or explicit `never`. Otherwise it validates the platform PCI protocol, infers default unplug policy from available frontend drivers if the user did not specify one, optionally writes the unplug bitmask to Xen's I/O port, and stores the resulting state. The exported query helpers interpret that stored state together with guest mode to tell other code whether PV NIC/disk devices should be expected.

## Dependencies
- Xen domain-mode helpers and Xen platform PCI I/O port constants.
- Early parameter parsing and optional frontend-presence helpers such as `xen_must_unplug_nics()` / `xen_must_unplug_disks()`.

## Integration Points
- Called from `enlighten_hvm.c` during HVM guest bring-up.
- Exported helper predicates are used by device/frontend selection code elsewhere in the Xen stack.

## Risks
- The policy space is intentionally overloaded: `unnecessary`, `all`, per-device bits, and `never` lead to subtly different mixed legacy/PV outcomes.
- Protocol/version mismatch largely degrades to no unplug, which can leave duplicate legacy and PV devices visible.

## Test/Build Signals
- Built with `CONFIG_XEN_PVHVM`.
- `early_param("xen_emul_unplug", ...)` is the primary configuration/test hook.
- Runtime `pr_info/pr_warn/pr_err` messages provide the main observability for protocol validation and default policy selection.
