# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/pci/pcie.c

## Purpose
Provides generation-independent PCIe orchestration: speed naming/conversion, version raising, init dispatch, and requested link-speed changes.

## Important APIs/Data Structures
Exports `nvkm_pcie_oneinit`, `nvkm_pcie_init`, and `nvkm_pcie_set_link`. Uses `enum nvkm_pcie_speed` and the `pcie` callback substructure in `struct nvkm_pci_func`.

## Control Flow
Init reads current PCIe version, raises it to the supported maximum if possible, calls chip-specific init, and applies any queued requested speed. `set_link` validates PCIe presence and callbacks, clamps requested speed to bus/card max, stores requested speed/width, and invokes chip-specific `set_link` when current speed differs.

## Dependencies
Depends on Linux PCI bus speed values, chip-specific callbacks from `priv.h`, and common logging.

## Integration Points
Called from `base.c` oneinit/init and available to external code that requests link changes. Chip files provide the hardware-specific callback implementation.

## Risks
The speed name array is indexed by enum values and assumes valid speeds. Version callbacks may be absent on minimal function tables. The fallback mapping treats speed code `0x17` as 8.0 GT/s until newer handling exists.

## Test/Build Signals
Runtime signals include max speed debug logs, version-upgrade logs/errors, clamped speed requests, and successful retraining on supported chips.
