# Research: sources/linux/arch/s390/mm/mmap.c

## Purpose
Supplies s390-specific userspace mmap layout policy: ASLR randomization, legacy vs top-down base selection, alignment constraints for shared/file/hugetlb mappings, and the architecture protection map.

## Important APIs/Data Structures
- Layout selectors: `arch_pick_mmap_layout()`, `arch_mmap_rnd()`, `mmap_base()`, `mmap_base_legacy()`, `mmap_is_legacy()`.
- Allocation search entry points: `arch_get_unmapped_area()` and `arch_get_unmapped_area_topdown()`.
- `get_align_mask()`: enforces extra alignment for hugetlb and some randomized mappings.
- `setup_protection_map()`: initializes the 16-entry `protection_map` consumed by `DECLARE_VM_GET_PAGE_PROT`.

## Control Flow
Process setup calls `arch_pick_mmap_layout()`, which chooses top-down or legacy layout based on personality, stack rlimit, and ASLR state. Individual mmap requests then enter one of the unmapped-area search functions, which validate fixed hints, build a `vm_unmapped_area_info` search descriptor, and finally pass the chosen address through `check_asce_limit()` so the mapping does not exceed the current address-space control-element coverage. The top-down path falls back to bottom-up allocation if its search fails.

## Dependencies
- Generic Linux mmap search helpers, personality flags, ASLR random helpers, and hugetlb file detection.
- s390 ELF/task layout constants such as `STACK_TOP`, `TASK_UNMAPPED_BASE`, `MMAP_RND_MASK`, and ASCE limit checking.

## Integration Points
- Governs all process virtual-address allocation strategy on s390.
- HugeTLB mappings feed into the same search path with different alignment rules.
- The protection map is consumed by generic VMA protection derivation.

## Risks
- Address-space placement must stay consistent with s390 ASCE growth limits; wrong validation can create unreachable VMAs.
- Top-down fallback behavior is important for large stacks and large mappings.
- Protection-map entries encode policy choices such as executable shared writable mappings (`PAGE_RWX`) and must match architecture expectations.

## Test/Build Signals
- ASLR behavior depends on `PF_RANDOMIZE` and the relevant randomization masks.
- `DECLARE_VM_GET_PAGE_PROT` ties this file into generic build machinery for page protections.
- Practical validation comes from mmap placement behavior, hugetlb alignment, and process startup under varied personalities/rlimits.
