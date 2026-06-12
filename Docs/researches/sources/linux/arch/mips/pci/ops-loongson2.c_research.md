# Research: sources/linux/arch/mips/pci/ops-loongson2.c

## Purpose
Provides PCI configuration-space access for Loongson 2 systems and exports CS5536 MSR access helpers layered on top of that PCI path.

## Important APIs/Data Structures
Exports `struct pci_ops loongson_pci_ops` plus `_rdmsr` and `_wrmsr` under `CONFIG_CS5536`. The core helper is `loongson_pcibios_config_access`, which issues type-0/type-1 config cycles and contains a special path for CS5536 internal MSR-backed config registers.

## Control Flow
For bus 0 accesses, the helper first checks whether the target is the CS5536 southbridge and whether the register lies below `PCI_MSR_CTRL`; those accesses are redirected to `cs5536_pci_conf_read4/write4`. Otherwise it generates a normal Loongson type-0 or type-1 config cycle, clears aborts, programs `LOONGSON_PCIMAP_CFG`, accesses the config window, and checks abort status. Read/write wrappers mask partial-width accesses. `_rdmsr` and `_wrmsr` synthesize a temporary PCI bus/device identity for the CS5536, serialize with `msr_lock`, and access the MSR address/data pseudo-registers through the same PCI ops.

## Dependencies
Depends on Loongson host-bridge register macros, optional CS5536 config helpers and register definitions, and generic PCI core interfaces.

## Integration Points
This backend is shared by Lemote Fuloong and 2F board support. The exported `_rdmsr`/`_wrmsr` helpers are consumed by fixup code such as `fixup-lemote2f.c`.

## Risks
The recursion avoidance comment in the CS5536 path is important: the special-case register range prevents dead loops when MSR helpers call back into PCI config access. Endianness, abort handling, and the mixed native/MSR path make this backend easy to regress.

## Test/Build Signals
Useful signals are successful generic PCI enumeration on Loongson boards, correct access to CS5536 config/MSR registers, and working dependent fixups such as EHCI setup on Lemote 2F systems.
