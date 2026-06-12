# Research: sources/linux/include/linux/hugetlb_inline.h

## Purpose
This small header provides inline predicates for detecting HugeTLB VM flags without forcing all users to include the larger HugeTLB interface. It centralizes checks for `VM_HUGETLB` and VMA flag bitsets.

## Important APIs/Data Structures
`is_vm_hugetlb_flags()` tests `vm_flags_t` for `VM_HUGETLB` when `CONFIG_HUGETLB_PAGE` is enabled. `is_vma_hugetlb_flags()` tests `vma_flags_t` with `vma_flags_test_any()` and `VMA_HUGETLB_BIT`. `is_vm_hugetlb_page()` is the public VMA predicate and delegates to `is_vm_hugetlb_flags(vma->vm_flags)`.

## Control Flow
Callers pass raw flags or a `struct vm_area_struct`. Enabled builds perform flag tests. Disabled builds return false, so generic MM paths can compile and naturally skip HugeTLB-specific behavior.

## Dependencies
The file includes `linux/mm.h` for VMA and flag definitions. Its behavior depends entirely on `CONFIG_HUGETLB_PAGE`.

## Integration Points
It is used by generic memory-management code that needs a fast HugeTLB predicate before including or calling heavier HugeTLB code. `hugetlb.h` also includes this header and uses `is_vm_hugetlb_page()` in zap wrappers.

## Risks
The predicate only reflects flags; it does not validate file type, hstate, or reservation state. Disabled builds always return false, so code that must fail loudly without HugeTLB support should not rely on this alone.

## Test/Build Signals
Compile with HugeTLB enabled and disabled. Runtime signals are correct branching of generic VMA operations, especially zap, fault, and mmap paths, when presented with HugeTLB and non-HugeTLB VMAs.
