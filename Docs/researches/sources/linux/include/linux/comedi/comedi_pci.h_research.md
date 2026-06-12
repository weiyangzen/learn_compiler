# Research: sources/linux/include/linux/comedi/comedi_pci.h

## Purpose
This header declares PCI bus integration helpers for COMEDI drivers.

## Important APIs/Data Structures
It defines missing vendor IDs for several data-acquisition vendors and declares helpers such as `comedi_to_pci_dev()`, `comedi_pci_enable()`, `comedi_pci_disable()`, `comedi_pci_detach()`, `comedi_pci_auto_config()`, `comedi_pci_auto_unconfig()`, driver register/unregister functions, and `module_comedi_pci_driver()`.

## Control Flow
A PCI driver probe path can call `comedi_pci_auto_config()` to create and attach a COMEDI device. Removal calls auto-unconfig. Low-level drivers can enable PCI resources, disable them, or detach through the COMEDI PCI helpers. The module macro registers both COMEDI and PCI driver pieces.

## Dependencies
It depends on PCI types, COMEDI core types, and module-driver registration macros.

## Integration Points
It bridges PCI probe/remove lifecycles with COMEDI core device allocation and driver registration.

## Risks
`dev->hw_dev` must map correctly back to `struct pci_dev`. PCI resource enable/disable and detach ordering must be balanced to avoid leaked regions or disabled devices still in use.

## Test/Build Signals
Build signals include PCI and COMEDI symbol availability. Runtime signals include successful auto-config on PCI probe, clean unconfig on remove, and correct resource release by detach/disable paths.
