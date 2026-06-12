# Research: sources/linux/arch/xtensa/mm/ioremap.c

**Purpose**
Wraps generic IO remapping with Xtensa-specific validation and no-op handling for statically mapped KIO windows.

**Important APIs/Data Structures**
- Exported `ioremap_prot()` and `iounmap()`.

**Control Flow**
`ioremap_prot()` converts the physical address to a PFN, warns if the target is normal RAM, then delegates to `generic_ioremap_prot()`. `iounmap()` checks whether the address lies in the Xtensa cached or bypass KIO windows and skips unmapping those permanent regions; all other mappings are released through `generic_iounmap()`.

**Dependencies**
- Linux generic IO mapping helpers and Xtensa IO window constants.

**Integration Points**
- Used by board/platform code and drivers on Xtensa when dynamic MMIO mappings are required.
- The permanent-window check matches the KIO setup done by `mm/mmu.c` and early boot.

**Risks**
- The KIO-window exemption is address-range based; if those constants drift from MMU programming, drivers may leak or incorrectly unmap mappings.
- Only warns on remapping RAM, so misuse can still proceed into subtle cache attribute issues.

**Test/Build Signals**
- Build signal: exports standard architecture IO-map hooks.
- Runtime signal: `WARN_ON(pfn_valid())` is the primary diagnostic for suspicious remaps.
