# Research: sources/linux/arch/sh/mm/pmb.c

## Purpose
- Implements SH PMB (Privileged Mapping Buffer) management, including mapping creation/removal, cacheability policy, uncached window maintenance, debugfs/sysdev exposure, and TLB/cache synchronization.

## Important APIs/Data Structures
- Important interfaces include PMB entry allocation/programming helpers, cache-flag computation, uncached resize/update logic, and the init hooks `pmb_debugfs_init`/`pmb_sysdev_init`.
- Locally defined functions include mk_pmb_entry, mk_pmb_addr, mk_pmb_data, pmb_ppn_in_range, pmb_cache_flags, pgprot_to_pmb_flags.

## Control Flow
- The code computes PMB/cache attributes, programs PMB entries from uncached context, flushes TLB/cache state around mapping changes, maintains the special uncached region, and exposes PMB state through init-time registration and diagnostics.

## Dependencies
- Includes architecture and kernel interfaces: linux/init.h, linux/kernel.h, linux/syscore_ops.h, linux/cpu.h, linux/module.h, linux/bitops.h, linux/debugfs.h, linux/fs.h, ....
- Depends on SH PMB hardware registers, uncached execution helpers, cache/TLB flush APIs, and optional debugfs/sysdev infrastructure.

## Integration Points
- Registers setup/init hooks: subsys_initcall(pmb_debugfs_init);; subsys_initcall(pmb_sysdev_init);.
- This is a deep integration point between MMIO/ioremap policy, uncached mappings, and SH-specific large mapping hardware.

## Risks
- PMB changes affect global address translation and cacheability, so ordering mistakes can corrupt execution environment long before normal MM faults are diagnosable.

## Test/Build Signals
- File size is 891 lines, which is a rough signal of maintenance complexity and review surface.
- `subsys_initcall` hooks and heavy use of cache/TLB synchronization are strong integration signals; runtime validation needs PMB map/unmap, uncached resize, and debugfs/sysdev inspection on PMB-capable CPUs.
