# Research: sources/linux/arch/mips/pci/ops-bonito64.c

## Purpose
Provides PCI configuration-space read/write operations for Bonito64-based MIPS boards.

## Important APIs/Data Structures
The main API is `struct pci_ops bonito64_pci_ops`. The critical helper is `bonito64_pcibios_config_access`, which programs Bonito config mapping registers and detects aborts. `CFG_SPACE_REG`, `ID_SEL_BEGIN`, and `MAX_DEV_NUM` encode the bridge’s address-generation rules.

## Control Flow
For bus 0, the backend emits type-0 config cycles using the IDSEL bit corresponding to the device slot; for subordinate buses it emits type-1 cycles. It clears abort bits, programs `BONITO_PCIMAP_CFG`, accesses the mapped config window, waits for writes to finish, and reports errors if master/target abort bits are set. Read/write wrappers handle byte/word masking on top of the 32-bit access primitive.

## Dependencies
Depends on Bonito64 MMIO register macros from `<asm/mips-boards/bonito64.h>` and the generic PCI core’s `pci_ops` interface.

## Integration Points
Used by Bonito-based host bridges and by Malta-class systems that expose this chipset. The wrapper functions satisfy generic PCI enumeration, resource assignment, and driver config-space access.

## Risks
Config-space access depends on exact type-0/type-1 addressing and explicit abort-bit management. Slot bounds are hardware-specific, and the backend returns generic errors rather than rich diagnostics, so misconfiguration can be hard to debug.

## Test/Build Signals
Runtime signals are successful config accesses on root and subordinate buses, proper handling of nonexistent devices via abort detection, and correct byte/word masking semantics.
