# Research: sources/linux/arch/x86/pci/direct.c

## Purpose
This file provides direct hardware PCI configuration-space access on x86. It implements type 1 and type 2 port-based config cycles, sanity-checks them, probes which mechanism works on the current machine, and installs the chosen raw PCI access operations.

## Important APIs/Data Structures
- `pci_conf1_read()` and `pci_conf1_write()` implement type 1 access, including support for extended config offsets up to 4095.
- `pci_direct_conf1` is the exported raw-ops table for type 1.
- `pci_conf2_read()` and `pci_conf2_write()` implement type 2 access for legacy hardware.
- `pci_direct_conf2` is the private raw-ops table for type 2.
- `pci_sanity_check()` validates that a candidate access method can find plausible devices on bus 0.
- `pci_check_type1()` and `pci_check_type2()` perform low-level probing of the two mechanisms.
- `pci_direct_probe()` selects an available mechanism and reserves the relevant I/O port regions.
- `pci_direct_init()` publishes the selected mode to the rest of the PCI stack.

## Control Flow
At boot, `pci_direct_probe()` first tries type 1 access if allowed by `pci_probe`. It reserves ports `0xCF8-0xCFF`, runs `pci_check_type1()`, and if successful installs `pci_direct_conf1` as `raw_pci_ops` and marks `port_cf9_safe`. If type 1 fails, it releases the ports and then optionally tries type 2 by reserving `0xCF8-0xCFB` and `0xC000-0xCFFF`, running `pci_check_type2()`, and installing `pci_direct_conf2` on success.

The individual read/write functions validate segment, bus, device/function, and register bounds, then serialize access with `pci_config_lock`, program the config-address ports, perform the in/out operation for the requested width, and restore any required port state.

`pci_direct_init()` is a simpler publication step used when the access type is already known: it assigns `raw_pci_ops`, and for type 1 may also publish `raw_pci_ext_ops` when I/O-based extended config support is enabled.

## Dependencies
- Uses port I/O helpers and x86 PCI global state from `asm/pci_x86.h`.
- Depends on `pci_config_lock`, `pci_probe`, `raw_pci_ops`, `raw_pci_ext_ops`, and `port_cf9_safe` from the wider x86 PCI layer.
- Uses DMI BIOS-year information during sanity checks.

## Integration Points
- Supplies the low-level `pci_raw_ops` consumed by `common.c` wrappers such as `raw_pci_read()` and `raw_pci_write()`.
- Serves as the fallback or default raw-config-space engine unless a platform-specific file such as `ce4100.c` overrides it.
- Exposes type-1 raw ops to other files directly, for example CE4100 fixups and early setup logic.

## Risks
- Direct config-port access is inherently hardware-sensitive; writing the wrong address or failing to restore state can affect unrelated devices.
- The sanity check is heuristic, especially on old systems; false positives or negatives can select the wrong access path.
- Type 2 support is legacy and more constrained, including the `dev & 0x10` restriction and 256-byte register limit.
- Extended config-space support through type 1 depends on `PCI_HAS_IO_ECS`; if that flag is wrong, base config may work while extended access fails.

## Test/Build Signals
- Build inclusion depends on `CONFIG_PCI_DIRECT`, and `direct.o` may also be pulled in by MMCONFIG support.
- Kernel logs explicitly report the selected configuration type for base and extended access.
- Successful reservation of the required I/O regions and a passing sanity check are the primary probe signals.
- `raw_pci_ops` and `raw_pci_ext_ops` becoming non-NULL are the main runtime indicators that the path is active.
