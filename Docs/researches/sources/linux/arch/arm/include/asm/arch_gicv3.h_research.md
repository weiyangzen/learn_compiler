# Research: sources/linux/arch/arm/include/asm/arch_gicv3.h

## Purpose
Supplies ARM32-specific inline accessors and I/O helpers for GICv3 CPU interface, redistributor, and ITS registers.

## Important APIs/data structures
- CP15 register aliases such as `ICC_EOIR1`, `ICC_IAR1`, `ICC_SGI1R`, `ICC_PMR`, `ICC_CTLR`, `ICC_SRE`.
- `CPUIF_MAP()` macro generating paired `read_*/write_*` sysreg wrappers.
- Low-level helpers `gic_write_dir()`, `gic_read_iar()`, `gic_write_ctlr()`, `gic_write_grpen1()`, `gic_write_sgi1r()`, `gic_write_sre()`, `gic_write_pmr()`.
- Non-atomic 64-bit MMIO helpers `__gic_writeq_nonatomic()` and `__gic_readq_nonatomic()`.
- `gicr_write_vpendbaser()` plus stubbed priority-masking helpers.

## Control flow
Most functions are direct inline register reads/writes with the required barrier semantics (`isb`, `dsb`). MMIO helpers split 64-bit accesses into ordered 32-bit halves. `gicr_write_vpendbaser()` is the only notable flow: it first clears the valid bit in the upper word if necessary, then writes the new 64-bit value non-atomically. Priority-masking functions are compiled as stubs that either return false or `WARN_ON_ONCE`.

## Dependencies
Depends on `linux/io.h`, non-atomic 64-bit I/O helpers, cache-flush support, barriers, and CP15/sysreg access macros from `asm/cp15.h`.

## Integration points
Used by ARM interrupt-controller code that wants GICv3-compatible access patterns from AArch32. The macros bridge AArch32 naming to generic `read_sysreg`/`write_sysreg` mechanisms and to redistributor/ITS MMIO programming.

## Risks
The deliberate use of split 64-bit accesses is correct only where the GIC specification allows it; callers must not generalize beyond the named registers. The priority-masking helpers being stubs means code paths expecting full GICv3 PMR behavior on arm32 will not get it here.

## Test/build signals
Build signal is successful inclusion in GICv3-capable ARM code. Runtime validation comes from interrupt-controller bring-up, SGI delivery, and redistributor/ITS programming behaving correctly on AArch32 systems.
