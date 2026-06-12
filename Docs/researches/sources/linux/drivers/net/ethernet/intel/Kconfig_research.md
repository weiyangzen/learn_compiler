# Research: sources/linux/drivers/net/ethernet/intel/Kconfig

## Purpose
This Kconfig file defines the Intel Ethernet vendor menu and the configuration symbols for Intel wired Ethernet drivers and related optional features. It gates the Intel driver questions under `NET_VENDOR_INTEL`, sources shared Intel library Kconfig files, and declares dependencies, selected helper subsystems, module names, and documentation pointers for the individual Intel drivers.

## Important APIs/Data Structures
- `config NET_VENDOR_INTEL` is the parent boolean that controls whether Intel Ethernet options are visible.
- `source "drivers/net/ethernet/intel/libeth/Kconfig"` and `source "drivers/net/ethernet/intel/libie/Kconfig"` include shared Intel library options.
- Main driver symbols include `E100`, `E1000`, `E1000E`, `IGB`, `IGBVF`, `IXGBE`, `IXGBEVF`, `I40E`, `I40EVF`, `ICE`, `FM10K`, `IGC`, and the sourced `IDPF` Kconfig.
- Compatibility symbol `IAVF` is tristate without prompt and is selected by `I40EVF` so the modern `CONFIG_IAVF` state mirrors the older visible `CONFIG_I40EVF` option.
- Optional feature symbols include `E1000E_HWTS`, `IGB_HWMON`, `IGB_DCA`, `IXGBE_HWMON`, `IXGBE_DCA`, `IXGBE_DCB`, `IXGBE_IPSEC`, `IXGBEVF_IPSEC`, `I40E_DCB`, `ICE_HWMON`, `ICE_SWITCHDEV`, `ICE_HWTS`, and `IGC_LEDS`.
- Dependency and selection clauses pull in PCI/PCI_MSI, HAS_IOPORT, PTP clock support, I2C, MDIO, PHYLIB, NET_DEVLINK, PLDMFW, auxiliary bus, shared Intel libraries, debug firmware logging, DCB, XFRM offload, GNSS constraints, DIMLIB, LIBETH_XDP, PACKING, DPLL, ETHTOOL_NETLINK, HWMON, LED, switchdev, PTM, and NET_SHAPER support as needed.

## Control Flow
- There is no runtime control flow; the file controls build-time menu visibility and symbol propagation.
- When `NET_VENDOR_INTEL` is disabled, all enclosed Intel driver prompts are skipped.
- Selecting a driver symbol causes the corresponding Makefile entry to build that driver object or subdirectory.
- Optional feature symbols become visible only when their base driver and required infrastructure symbols are available.
- Some features default to enabled when dependencies are satisfied, such as hardware monitoring, DCA, IPSec offload, switchdev, cross timestamping, and IGC netdev LED trigger support.

## Dependencies
- Most physical drivers depend on PCI or PCI_MSI, and many modern drivers depend on `PTP_1588_CLOCK_OPTIONAL`.
- Older or specific drivers add constraints such as `HAS_IOPORT` for `E1000`, `!SPARC32 || BROKEN` for `E1000E`, `ETHTOOL_NETLINK` for `IGC`, and `GNSS || GNSS = n` for `ICE`.
- Feature options guard against invalid built-in/module combinations, for example `!(IGB=y && HWMON=m)`, `!(IXGBE=y && DCA=m)`, or `LEDS_CLASS=y || IGC=m`.
- Shared Intel library symbols are included from sibling Kconfig files and selected by drivers such as `I40E`, `IAVF`, and `ICE`.

## Integration Points
- The Intel Makefile consumes these symbols through `obj-$(CONFIG_...)` entries to include driver directories or objects.
- Driver documentation references under `Documentation/networking/device_drivers/ethernet/intel/` are advertised in help text for user configuration.
- The `I40EVF` to `IAVF` compatibility path preserves old configuration workflows while building the modern iavf module.
- Feature symbols connect Intel drivers to kernel subsystems including hwmon, DCA, DCB, XFRM offload, devlink, switchdev, PTP, DPLL, LEDs, and firmware logging.
- Sourced library Kconfigs coordinate shared Intel support code used by several drivers and by the Makefile's unconditional or conditional library subdirectories.

## Risks
- Incorrect dependencies can expose drivers on unsupported architectures or hide valid configurations.
- `select` statements can force subsystem symbols on; if selected helpers require unmet prerequisites, randconfig builds can fail.
- Built-in versus module constraints are especially important for helper subsystems such as HWMON, DCA, and LED classes.
- The `I40EVF`/`IAVF` compatibility relationship must remain aligned with the Makefile and module naming, or users may select one symbol and fail to build the expected module.
- Optional features with default `y` increase build surface and may expose missing dependencies in uncommon configurations.
- Sourced `libeth`, `libie`, and `idpf` Kconfig files are part of the menu contract; changes in those files can affect this file's symbols even though they are external to this report.

## Test/Build Signals
- Kernel `allmodconfig`, `allyesconfig`, and `randconfig` builds are useful for catching dependency and selected-symbol problems.
- Targeted config tests should build each module advertised in help text: `e100`, `e1000`, `e1000e`, `igb`, `igbvf`, `ixgbe`, `ixgbevf`, `i40e`, `iavf`, `ice`, `fm10k`, and `igc`.
- Feature coverage should include HWMON, DCA, DCB, XFRM offload, switchdev, hardware timestamping, LEDs, debugfs firmware logging, devlink, and DPLL combinations.
- Menuconfig review should confirm that Intel options appear only under `NET_VENDOR_INTEL` and that hidden `IAVF` follows visible `I40EVF`.
