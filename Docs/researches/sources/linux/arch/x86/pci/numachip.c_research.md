# Research: sources/linux/arch/x86/pci/numachip.c

## Purpose
`numachip.c` provides a specialized MMCONFIG access backend for Numascale NumaConnect systems, mainly to prevent unsafe accesses to AMD northbridge slots while still using ECAM-style accesses.

## Important APIs/data structures
- `limit`: cached maximum legal devfn on bus 0 for AMD northbridges.
- `pci_mmcfg_numachip`: replacement `struct pci_raw_ops`.
- `pci_dev_base()`: resolves a device’s MMCONFIG virtual base from `pci_mmcfg_list`.
- `pci_numachip_init()`: installs the backend and computes the protected limit.

## Control flow
Initialization reads AMD HyperTransport fabric sizing from `00:18.0`, derives the last valid northbridge devfn, and replaces both `raw_pci_ops` and `raw_pci_ext_ops`. Subsequent reads/writes reject bus/devfn/reg overflows and silently suppress accesses beyond the computed bus-0 limit.

## Dependencies
It depends on `raw_pci_read()` for the bootstrap query, `pci_mmconfig_lookup()` for region lookup, and x86 MMIO config access helpers for actual reads and writes.

## Integration points
This file plugs into the same raw PCI accessor layer as the normal ECAM backends but overrides both legacy and extended accessors for Numachip hardware.

## Risks
The correctness of the protection logic depends on the AMD fabric register interpretation. If `limit` is wrong, legitimate devices may become inaccessible or unsafe accesses may leak through.

## Test/build signals
The key signal is successful completion of `pci_numachip_init()` with non-error `raw_pci_read()`. There are no dedicated logs; behavior is mostly inferred from successful config-space access on Numachip systems.
