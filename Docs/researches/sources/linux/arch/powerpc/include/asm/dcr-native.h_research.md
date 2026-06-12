# Research: sources/linux/arch/powerpc/include/asm/dcr-native.h

## Purpose
Implements native Device Control Register accessors for PowerPC, including direct, indexed, and indirect DCR access paths.

## Important APIs/data structures
`dcr_host_native_t` stores a base offset. The public macro layer includes `dcr_map_native`, `dcr_read_native`, and `dcr_write_native`. Lower-level helpers are `mfdcrx()`, `mtdcrx()`, `mfdcr`, `mtdcr`, `__mfdcri()`, `__mtdcri()`, and `__dcri_clrset()`, guarded by the global `dcr_ind_lock`.

## Control flow
Direct accesses prefer compile-time constant `mfdcr/mtdcr` instructions, fall back to indexed `mfdcrx/mtdcrx` when `CPU_FTR_INDEXED_DCR` is present, and otherwise call table-based helpers `__mfdcr/__mtdcr`. Indirect accesses serialize with `dcr_ind_lock`, program address/data registers, then read/modify/write through the selected indexed or table-based path.

## Dependencies
Depends on `linux/spinlock.h`, `asm/cputable.h`, `asm/cpu_has_feature.h`, and `linux/stringify.h`.

## Integration points
Forms the implementation backing `asm/dcr.h` and any PowerPC code that controls 4xx/embedded devices through DCR space.

## Risks
DCR operations are hardware-global and ordering-sensitive. The indirect helpers must take the lock or concurrent accesses can corrupt device register selection. Feature detection must also match the actual instruction support.

## Test/build signals
Build signals are successful compilation for both indexed and non-indexed DCR-capable systems. Runtime confidence comes from reliable access to DCR-backed controllers and absence of lockless indirect-register corruption.
