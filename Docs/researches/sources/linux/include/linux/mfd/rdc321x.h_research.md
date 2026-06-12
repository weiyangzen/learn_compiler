# Research: sources/linux/include/linux/mfd/rdc321x.h

## Purpose
`rdc321x.h` provides the minimal shared definitions for RDC321x southbridge MFD children. It names PCI configuration register offsets for watchdog and GPIO blocks, declares the GPIO count, and defines platform data structures that pass the southbridge PCI device pointer to child drivers.

## Important APIs/Data Structures
The register macros identify PCI config offsets: `RDC321X_WDT_CTRL`, GPIO control/data register pairs for the first and second GPIO banks, and `RDC321X_NUM_GPIO` as the total GPIO line count. `struct rdc321x_gpio_pdata` carries the southbridge `pci_dev` and maximum GPIO count. `struct rdc321x_wdt_pdata` carries the same southbridge `pci_dev` for the watchdog child.

## Control Flow
The MFD core discovers the southbridge PCI device and passes that `struct pci_dev *` into GPIO and watchdog child platform data. Children then use the PCI config offsets defined here to access their block-specific registers. This header does not implement access helpers, locking, or probe flow.

## Dependencies
The header includes `<linux/types.h>` and `<linux/pci.h>`, tying all consumers to PCI config-space access rather than MMIO or regmap.

## Integration Points
The GPIO child driver integrates through `struct rdc321x_gpio_pdata`, `max_gpios`, bank control/data offsets, and `RDC321X_NUM_GPIO`. The watchdog child integrates through `struct rdc321x_wdt_pdata` and `RDC321X_WDT_CTRL`. The shared `pci_dev` pointer is the handoff point from MFD core to children.

## Risks
Register access goes through southbridge PCI configuration space, so callers must preserve correct serialization and use PCI APIs appropriate for config registers. `max_gpios` can restrict the hardware maximum; child drivers must honor it rather than assuming all 59 GPIOs exist. Passing a stale or wrong PCI device pointer would redirect all child accesses.

## Test/Build Signals
Build signals include successful compilation of RDC321x GPIO and watchdog children with the platform data structures. Runtime signals include child devices receiving a valid southbridge `pci_dev`, GPIO bank reads/writes affecting expected lines, watchdog control register access working, and no out-of-range GPIO registration beyond `max_gpios`.
