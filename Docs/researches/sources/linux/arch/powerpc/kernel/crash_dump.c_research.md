# Research: sources/linux/arch/powerpc/kernel/crash_dump.c

## Purpose
Implements PowerPC kdump support pieces: reserving and building branch trampolines for crash entry, exposing old-memory reads, distinguishing kdump from fadump, and safely freeing reserved crash pages around RTAS.

## Important APIs/data structures
- `reserve_kdump_trampoline()` and `setup_kdump_trampoline()`: reserve low memory and populate trampoline instructions.
- `create_trampoline(unsigned long addr)`: writes a `nop` plus a branch that reaches `addr + 32MB`.
- `copy_oldmem_page()`: reads physical memory from either direct map or temporary cached ioremap into an `iov_iter`.
- `is_kdump_kernel()`: exported predicate.
- `crash_free_reserved_phys_range()`: RTAS-aware reserved page release helper.

## Control flow
- Non-static-kernel builds reserve low memory and populate 8-byte trampoline slots across the kdump trampoline range, plus FWNMI reset/mcheck entrypoints on pSeries.
- Crash dump readers call `copy_oldmem_page()`, which chooses direct mapped memory for DRAM and `ioremap_cache()` for non-RAM ranges.
- `is_kdump_kernel()` deliberately excludes fadump-active cases even when `elfcorehdr_addr` is set.
- RTAS builds skip freeing pages that overlap the firmware RTAS region.

## Dependencies
- Uses memblock, crash dump, text patching, RTAS, FWNMI, and fadump interfaces from kernel and PowerPC headers.

## Integration points
- Hooked into crashkernel/kexec boot paths and oldmem readers.
- Interacts with platform firmware through RTAS properties and optional pSeries FWNMI symbols.

## Risks
- Trampoline correctness is address-range sensitive; the branch construction assumes a specific 32MB reach workaround.
- Freeing reserved crash pages without excluding RTAS would corrupt firmware-owned memory.
- Old-memory access must distinguish RAM from non-RAM correctly to avoid invalid virtual accesses.

## Test/build signals
- Build signals include presence or absence of `CONFIG_NONSTATIC_KERNEL` and `CONFIG_PPC_RTAS`.
- Runtime signals are successful crashkernel boot, valid oldmem reads, and correct discrimination between kdump and fadump environments.
