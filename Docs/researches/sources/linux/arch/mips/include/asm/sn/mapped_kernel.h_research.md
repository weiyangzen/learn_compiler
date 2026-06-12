# Research: sources/linux/arch/mips/include/asm/sn/mapped_kernel.h

## Purpose
This header defines the address-translation helpers for SGI SN mapped kernels, where kernel sections are linked into a mapped segment and need conversion back to physical or K0 addresses.

## Important APIs/Data Structures
The file exports only macros. Important ones are `REP_BASE`, the raw conversions `MAPPED_ADDR_RO_TO_PHYS` and `MAPPED_ADDR_RW_TO_PHYS`, node-aware physical-base lookups `MAPPED_KERN_RO_PHYSBASE(n)` and `MAPPED_KERN_RW_PHYSBASE(n)`, the final translation helpers `MAPPED_KERN_RO_TO_PHYS(x)` and `MAPPED_KERN_RW_TO_PHYS(x)`, and the derived K0 aliases `MAPPED_KERN_RO_TO_K0(x)` and `MAPPED_KERN_RW_TO_K0(x)`.

## Control Flow
The entire logic is compile-time selection around `CONFIG_MAPPED_KERNEL`. When mapped-kernel support is enabled, RW sections are treated as having a 16 MiB virtual bump and both RO/RW translations OR in per-node physical base addresses from `hub_data(n)->kern_vars`. Without mapped-kernel support, both translations reduce to subtracting `REP_BASE`.

## Dependencies
The file includes `<linux/mmzone.h>` and `<asm/addrspace.h>`, and it assumes the existence of `hub_data()`, `get_nasid()`, and the `kern_vars` fields described in `asm/sn/klkernvars.h`. It is tightly coupled to the linker-script behavior described in the block comment.

## Integration Points
Early boot code, relocation-sensitive SGI SN kernel code, and any path that must translate a mapped kernel symbol into a physical or K0 address integrate through these macros. The header’s comments also tie it directly to linker-script and loader behavior.

## Risks
The macros encode deep assumptions about section placement, the 16 MiB RW bump, and loader behavior. A linker-script change without matching updates here will break address translation silently. The translations also depend on correct per-node `kern_vars` setup, so boot metadata corruption has immediate consequences.

## Test/Build Signals
Build signal: successful compilation under both mapped-kernel and non-mapped-kernel configurations, plus consistency with the selected linker script. Runtime signals are correct access to mapped kernel text/data via physical or K0 aliases during early boot and NUMA-local execution.
