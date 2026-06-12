# Research: sources/linux/drivers/crypto/ccp/hsti.h

## Purpose
Provides the narrow exported interface for PSP security-attribute support: the sysfs attribute group and the one-time initialization routine that may populate it.

## Important APIs/Data Structures
- `extern struct attribute_group psp_security_attr_group` is consumed by device registration code to attach sysfs files.
- `int psp_init_hsti(struct psp_device *psp)` is the PSP-core hook that populates capability bits and emits TSME notices when needed.

## Control Flow
- No executable logic lives here; it formalizes the dependency direction so PCI/platform code can publish the attribute group and PSP core code can invoke HSTI setup without including `hsti.c` internals.

## Dependencies
- Implicitly depends on `struct psp_device` from the PSP layer.
- Exists specifically to connect `hsti.c` to `psp-dev.c` and `sp-pci.c`.

## Integration Points
- Used by `psp-dev.c` during PSP initialization.
- Used by `sp-pci.c` when assembling sysfs group lists.

## Risks
- Minimal by itself, but the exported `attribute_group` symbol means ABI expectations inside the driver must stay consistent with the sysfs files generated in `hsti.c`.

## Test/Build Signals
- Build success requires type compatibility with sysfs core and PSP device declarations.
- Runtime signal is indirect: if the group is wired correctly, the PCI driver can expose the HSTI-derived sysfs attributes.
