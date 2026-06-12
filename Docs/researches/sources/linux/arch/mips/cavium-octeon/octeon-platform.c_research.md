# Research: sources/linux/arch/mips/cavium-octeon/octeon-platform.c

## Purpose
- Performs Octeon platform-specific device-tree fixups and device publication, especially for USB blocks, RNG registration, Ethernet PHY/MAC population, bootbus devices, and board-specific node pruning.
- Converts generic or built-in DT descriptions into a board-accurate runtime device topology before `of_platform_populate()` instantiates devices.

## Important APIs and Data Structures
- USB support centers on `octeon2_usb_reset()`, `octeon2_usb_clocks_start()`, `octeon_ehci_device_init()`, and `octeon_ohci_device_init()` with `usb_ehci_pdata`/`usb_ohci_pdata`.
- DT rewrite helpers include `octeon_fdt_set_phy()`, `octeon_fdt_set_mac_addr()`, `octeon_fdt_rm_ethernet()`, `octeon_fdt_pip_port()`, `octeon_fdt_pip_iface()`, `octeon_fill_mac_addresses()`, and `octeon_prune_device_tree()`.
- `octeon_ids[]` enumerates DT compatibles eligible for publication via `of_platform_populate()`.
- Uses libfdt mutation primitives such as `fdt_setprop_inplace*`, `fdt_nop_node()`, `fdt_nop_property()`, and `fdt_set_name()`.

## Control Flow
- Early boot may call `octeon2_usb_reset()` through `arch_initcall`, resetting EHCI/OHCI state only on Octeon II hardware.
- Device-initcall stages then register EHCI, OHCI, and RNG platform devices if the DT and hardware features indicate they exist.
- `octeon_prune_device_tree()` validates the DT header, walks `/aliases`, and selectively rewrites or removes management Ethernet, PIP interfaces, I2C, MDIO, UART, compact flash, LED, and USB nodes based on SoC model and bootinfo.
- MAC fixup paths synthesize addresses from bootinfo and populate invalid `local-mac-address` properties; PHY fixups retarget or remove nodes depending on board MII layout.
- Finally `octeon_publish_devices()` invokes `of_platform_populate()` with a constrained compatible table.

## Dependencies
- Depends on OF/libfdt infrastructure, platform device APIs, USB platform headers, and Cavium board helper calls such as `cvmx_helper_board_get_mii_address()`.
- Consumes boot metadata through globals initialized in `setup.c`, notably `octeon_bootinfo` and `initial_boot_params`.

## Integration Points
- `device_tree_init()` in `setup.c` decides whether this file will prune an internal DT or merely fill MAC addresses.
- The USB power and clock callbacks are consumed by generic EHCI/OHCI platform drivers.
- Device publication links architecture boot code to driver probing by materializing DT-described buses and platform devices.

## Risks
- The file mutates the live FDT in place; wrong offsets, phandles, or range calculations can produce hard-to-debug probe failures later.
- Board-specific heuristics are spread across switch statements and alias-name conventions, so new boards can fail silently if bootinfo and DT disagree.
- Compact-flash and LED bootbus rewrites assume CSR-derived chip-select layout; stale bootloader data can remove nodes or assign invalid ranges.

## Test/Build Signals
- Contains `arch_initcall` and multiple `device_initcall` registrations, so ordering during boot matters.
- Runtime validation should include DT boot with internal DTB, passed DTB, and appended DTB paths, plus enumeration of USB, Ethernet, UART, CF, and LED devices on multiple SoC families.
- Successful platform population and absence of libfdt mutation errors are key boot-time signals.
