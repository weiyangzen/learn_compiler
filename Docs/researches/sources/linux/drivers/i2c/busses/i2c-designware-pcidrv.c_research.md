# Research: sources/linux/drivers/i2c/busses/i2c-designware-pcidrv.c

## Purpose
This file is the PCI front-end for Synopsys DesignWare I2C controllers. It maps PCI resources, supplies platform-specific bus numbering, timing overrides, clock callbacks, and model flags, then delegates adapter behavior to the shared DesignWare core.

## Important APIs/Data Structures
`enum dw_pci_ctl_id_t` selects controller profiles for Medfield, Merrifield, BayTrail, CherryTrail, Haswell, Elkhart Lake, and AMD Navi. `struct dw_scl_sda_cfg` stores legacy timing counters, and `struct dw_pci_controller` stores bus number, flags, setup callback, timing config, and clock callback. The PCI ID table maps device IDs to controller profiles.

## Control Flow
`i2c_dw_pci_probe()` validates profile index, enables PCI, maps BAR 0, allocates `dw_i2c_dev`, allocates one IRQ vector, fills base/IRQ/device/flags/clock callback, invokes profile setup, parses firmware timings, configures the DesignWare core, applies legacy HCNT/LCNT/SDA hold overrides, sets adapter owner/class/number, and calls `i2c_dw_probe()`. For AMD Navi GPU controllers, it additionally registers a CCGx UCSI I2C client. Removal disables the controller, forbids runtime PM, gets a PM reference, and unregisters the adapter.

## Dependencies
The file depends on PCI APIs, runtime PM, power-supply software-node properties for AMD dGPU UCSI scope, the DesignWare core/common/master modules, and `i2c-ccgx-ucsi.h`.

## Integration Points
The PCI driver is registered with `module_pci_driver()`. Controller setup callbacks derive fixed bus numbers for older Intel platforms and set AMD Navi model/polling flags. Shared DesignWare PM ops are attached to the PCI driver's device driver.

## Risks
Legacy timing tables can override firmware-derived timing and must match specific SoCs. AMD Navi uses `ACCESS_POLLING` and the master quirk path, so it bypasses normal IRQ behavior. UCSI child registration failure tears down the adapter. Probe uses profile globals, so per-device mutation of `controller->bus_num` can be subtle if multiple matching devices probe.

## Test/Build Signals
Build requires PCI and DesignWare I2C support. Runtime signals include PCI enable/map/IRQ-vector success, adapter registration with expected bus numbers, runtime PM autosuspend, AMD Navi UCSI child creation, and correct remove path without leaked adapter or IRQ vectors.
